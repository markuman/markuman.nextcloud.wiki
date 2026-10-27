## Security of the install role

Most Nextcloud installers call it a day once certbot worked. `markuman.nextcloud.nextcloud` is just getting started at that point.
It is a dedicated-server installer with defense in depth, a real WAF in blocking mode and logs that don't leak your app passwords.
Bigger, meaner and considerably cooler than the usual "docker run and pray" setup.

| | typical nextcloud install | `markuman.nextcloud.nextcloud` |
| --- | --- | --- |
| web application firewall | none | ModSecurity v3 + OWASP CRS, **blocking** by default, with the nextcloud exclusions |
| php execution | apache setups typically execute any `.php` file in the webroot | only nextcloud's own entry points reach php-fpm, a webshell dropped into an app directory is not executed |
| waf audit log | - | waf hits only, no request headers or bodies, `0640` |
| os and ssh | distro defaults | [`devsec.hardening`](https://github.com/dev-sec/ansible-collection-hardening) os + ssh hardening |
| firewall | maybe | ufw, ssh rate limited, fail2ban |
| nextcloud download | `curl \| tar` | verified with `gpgv` against a dedicated keyring |
| config change | restart and hope | `nginx -t` before every reload, a broken rule never takes nginx down |
| tests | "works on my machine" | full role run + idempotence + attack payloads in a Debian 13 container on every push |

### Layers

A request has to get through all of them:

1. **network** - ufw only opens 22 (rate limited), 80, 443 and 3478 for talk. fail2ban with the Debian default sshd jail. ssh is limited to `nextcloud_system_user` with key auth (`devsec.hardening.ssh_hardening`).
2. **tls and headers** - mozilla intermediate config (TLS 1.2/1.3, no session tickets), HSTS, `nosniff`, `SAMEORIGIN`, `no-referrer`, `noindex`. `server_tokens off`, no `X-Powered-By`.
3. **nginx** - `data`, `config`, `lib`, `3rdparty`, `occ`, dotfiles etc. return 404. Only `index`, `remote`, `public`, `cron`, `status`, `ocs`, the updater and the richdocumentscode proxy are passed to php-fpm, everything else ending in `.php` goes through `index.php`. `cgi.fix_pathinfo = 0`.
4. **ModSecurity** - every dynamic request runs through the OWASP Core Rule Set (anomaly scoring, paranoia level 1). Static assets skip the WAF.
5. **php-fpm** - own `nextcloud` pool, own socket (`0660`).
6. **nextcloud** - `bruteforcesettings` and `twofactor_totp` are installed by default, unused app tokens are removed after 21 days, background jobs via cron.
7. **backend** - mariadb only on `127.0.0.1`, `local-infile = 0`, root via `unix_socket` (there is no root password to leak). coturn without cli and with all private/loopback peer ranges denied, so talk can't be abused to reach your LAN.

### ModSecurity

The role does **not** use the Debian default `/etc/nginx/modsecurity.conf`. That one logs request headers and bodies
(including `Authorization` headers with app passwords and session cookies) into a world readable audit log and uses `/tmp` for its state.

```
/etc/nginx/modsec/
├── main.conf              entry point (modsecurity_rules_file)
├── engine.conf            libmodsecurity base config
├── nextcloud.conf         paranoia level, crs nextcloud exclusions, role exclusions
├── rules-before-crs/      nextcloud_modsecurity_custom_rules, phase before_crs
└── rules-after-crs/       nextcloud_modsecurity_custom_rules, phase after_crs
```

load order:

1. `engine.conf`
2. `/etc/modsecurity/crs/crs-setup.conf`
3. `nextcloud.conf`
4. `/etc/modsecurity/crs/REQUEST-900-EXCLUSION-RULES-BEFORE-CRS.conf`
5. `rules-before-crs/*.conf`
6. the CRS (`/usr/share/modsecurity-crs/rules/*.conf`)
7. `rules-after-crs/*.conf`
8. `/etc/modsecurity/crs/RESPONSE-999-EXCLUSION-RULES-AFTER-CRS.conf`

what the role configures:

| | |
| --- | --- |
| engine | `On` (blocking). `DetectionOnly` for tuning |
| request bodies | inspected up to 100M (`ProcessPartial` above), json and xml are parsed, broken bodies and invalid multipart are rejected with 400 |
| webdav uploads | `PUT`/`MOVE`/`COPY` on `remote.php`/`public.php` skip the body inspection, uploads of any size work |
| OCS API | `PUT`, `PATCH` and `DELETE` are allowed (users, groups, talk, ...) |
| response bodies | not inspected, no buffering of large downloads |
| tmp and data | `/var/cache/modsecurity`, owned by `www-data`, `0750` |
| audit log | `/var/log/nginx/modsec_audit.log`, `www-data:adm 0640`, only WAF hits and 5xx, parts `AFHZ` (no request headers, bodies or uploads) |
| reload | `nginx -t` first, then reload |

Rule ids 1000-1099 belong to the role.

#### Own rules

```yml
nextcloud_modsecurity_custom_rules:
  # block shell field separator tricks in the url
  - name: 10-block-shell-ifs
    content: |
      SecRule REQUEST_URI_RAW "@contains ${IFS}" "id:10000,phase:1,deny,status:403,log,msg:'shell IFS in uri'"

  # false positive on a single parameter
  - name: 20-calendar-description
    phase: after_crs
    content: |
      SecRuleUpdateTargetById 942100 "!ARGS:description"
```

* one file per item, `phase` is `before_crs` (default) or `after_crs`
* files that are no longer listed are removed
* regex selectors with a pipe (`REQUEST_COOKIES:/^(a|b)/`) break the SecLang parser and with it nginx. the role refuses them, split them into several rules

#### Tuning

1. `nextcloud_modsecurity_engine: DetectionOnly` and optionally `nextcloud_modsecurity_audit_log_parts: ABFHZ`
2. use nextcloud, then `grep -o '\[id "[0-9]*"\]' /var/log/nginx/modsec_audit.log | sort | uniq -c`
3. add an exclusion with `nextcloud_modsecurity_custom_rules`
4. back to `On` and `AFHZ` - `B` contains app passwords

### Real world example

October 2026, from the access log of a nextcloud behind this setup:

```
GET /x$(echo${IFS}Qj1QRDl3YUhB...|base64${IFS}-d|sh)x/%2e%2e/apps/richdocumentscode/proxy.php?status
GET /x$(echo${IFS}Qj1QRDl3YUhB...|base64${IFS}-d|sh)x/../apps/richdocumentscode/proxy.php?status
```

The base64 decodes to a shell script that writes a php upload webshell (`X_878384.php`, "Uploader by X-MrG3P5")
into `apps/richdocumentscode/` of every common nextcloud path (`/var/www/nextcloud`, `/var/www/html`, snap, `/srv`, ...).
A blind spray, not a targeted attack.

What happens with this role:

* **WAF** - the path traversal rules `930100` and `930110` (matches twice) add up to an anomaly score of 15, `949110` blocks with 403. php never sees the request.
* **nginx** - even if the dropper had worked, `/apps/richdocumentscode/X_878384.php` is not on the list of php entry points. nginx sends it to `index.php`, nextcloud answers 404. The webshell is dead weight on disk.
* **tests** - both requests are part of `make test-role`, they must return 403.

The same payload *without* the path traversal (`/apps/richdocumentscode/proxy.php/x$(...)x`) is not caught by the CRS on paranoia level 1.
The `10-block-shell-ifs` rule above closes that gap if you want it.

### What the role does not do

* nextcloud updates - use the nextcloud updater or `occ upgrade`. Debian packages are upgraded on every run (`upgrade: safe`).
* CRS 4 - Debian 13 ships CRS 3.3.7, which still contains the nextcloud exclusions in the core.
* backups - your job. The [`s3_bucket`](s3_bucket) module and restic are a nice combination though.
