## `markuman.nextcloud.nextcloud`

Installs Nextcloud on a dedicated **Debian 13 (trixie)** server:

* php 8.4 (php-fpm), mariadb 11.8, redis (file locking)
* nginx with ModSecurity v3 and the OWASP Core Rule Set in blocking mode, including the nextcloud exclusions ([security](security))
* let's encrypt certificates via certbot
* coturn for talk
* os and ssh hardening with [`devsec.hardening`](https://github.com/dev-sec/ansible-collection-hardening), ufw and fail2ban
* background jobs with cron

New installations get `nextcloud_version`. The role never overwrites an existing installation,
updates are done with the nextcloud updater or `occ upgrade`.

Full documentation: `ansible-doc -t role markuman.nextcloud.nextcloud`

| Collection | OS | Nextcloud | PHP | MariaDB | Webserver | EOL |
| --- | --- | --- | --- | --- | --- | --- |
| <= 9 | Ubuntu 20.04 | <= 23 | 7.4 | 10.3 | caddy | 2022.12 |
| <= 28 | Ubuntu 22.04 | <= 28 | 8.1 | 10.6 | caddy | 2024.09 |
| <= 29 | Ubuntu 24.04 | <= 29 | 8.3 | 10.11 | caddy | 2026.09 |
| >= 35 | Debian 13 | >= 35 | 8.4 | 11.8 | nginx + ModSecurity | 2028.08 |

### Requirements

* collections `ansible.mariadb`, `ansible.posix`, `community.general` and `devsec.hardening` (installed as dependencies of `markuman.nextcloud`)
* a DNS record of `nextcloud_fqdn` pointing to the server, for let's encrypt

### Example

```yml
- hosts: my.cloud.tld
  become: true

  vars:
    nextcloud_system_user: some_ssh_user
    nextcloud_system_user_ssh_key: https://github.com/markuman.keys

    nextcloud_fqdn: my.cloud.tld
    nextcloud_letsencrypt_mail: my@cloud.tld

    nextcloud_db_password: some_random_nextcloud_database_password

    nextcloud_admin_user: admin
    nextcloud_admin_password: some_strong_password

  roles:
    - markuman.nextcloud.nextcloud
```

### Variables

All variables are validated with `meta/argument_specs.yml`.

**required**

| variable | |
| --- | --- |
| `nextcloud_fqdn` | domain of the nextcloud instance |
| `nextcloud_admin_user` / `nextcloud_admin_password` | nextcloud admin |
| `nextcloud_db_password` | password of the database user |
| `nextcloud_system_user` | linux user for ssh access (with sudo) |
| `nextcloud_system_user_ssh_key` | ssh public key(s) or an url to them, e.g. `https://github.com/<user>.keys` |
| `nextcloud_letsencrypt_mail` | only with `nextcloud_tls_mode: letsencrypt` |

**optional**

| variable | default | |
| --- | --- | --- |
| `nextcloud_version` | `35.0.2` | only for new installations |
| `nextcloud_tls_mode` | `letsencrypt` | or `selfsigned` (Debian snakeoil, testing only) |
| `nextcloud_apps` | `[bruteforcesettings, twofactor_totp]` | additional apps |
| `nextcloud_install_talk` | `true` | talk (spreed) and coturn |
| `nextcloud_install_media` | `true` | memories, previewgenerator, recognize, richdocuments, richdocumentscode (x86_64 only), ffmpeg |
| `nextcloud_install_redis` | `true` | |
| `nextcloud_default_phone_region` | | ISO 3166-1 country code, e.g. `DE` |
| `nextcloud_extra_config` | `{}` | `occ config:import` format (keys `system` and `apps`) |
| `nextcloud_max_upload_size` | `10G` | nginx and php |
| `nextcloud_hsts_max_age` | `31536000` | `0` disables the header |
| `nextcloud_modsecurity_engine` | `On` | or `DetectionOnly`, `Off` |
| `nextcloud_modsecurity_paranoia_level` | `1` | 1 to 4 |
| `nextcloud_php_memory_limit` | `1G` | |
| `nextcloud_php_fpm` | `{max_children: 120, start_servers: 12, min_spare_servers: 8, max_spare_servers: 40}` | |
| `nextcloud_opcache_interned_strings_buffer` | `16` | |
| `nextcloud_innodb_buffer_pool_size` | `1G` | |
| `nextcloud_remove_unused_authtokens_after_days` | `21` | `0` disables it |
| `nextcloud_webroot` / `nextcloud_data_dir` | `/var/www/nextcloud` / `/var/www/nextcloud/data` | |
| `nextcloud_db_name` / `nextcloud_db_user` | `nextcloud` / `nextcloud` | |
| `nextcloud_coturn_listening_ip` | default ipv4 address | |
| `nextcloud_manage_hostname` | `true` | hostname and `/etc/hosts` from `nextcloud_fqdn` |
| `nextcloud_firewall` | `true` | ufw |
| `nextcloud_reboot` | `true` | reboot if `/var/run/reboot-required` exists |
| `nextcloud_os_hardening` / `nextcloud_ssh_hardening` | `true` | `devsec.hardening` |
| `nextcloud_os_auditd_max_log_file_action` | `rotate` | passed to `os_hardening` |
| `nextcloud_ssh_allow_users` | `nextcloud_system_user` | passed to `ssh_hardening` |
| `nextcloud_ssh_max_auth_retries` | `5` | passed to `ssh_hardening` |

MariaDB `root@localhost` uses `unix_socket` authentication (Debian default), there is no root password.

If ModSecurity blocks legit requests, set `nextcloud_modsecurity_engine: DetectionOnly` and check `/var/log/nginx/modsec_audit.log`.

### Firewall

| direction | port |
| --- | --- |
| in | 22/tcp (rate limited) |
| in | 80/tcp, 443/tcp |
| in | 3478/tcp+udp (coturn, with `nextcloud_install_talk`) |
| out | 22/tcp (ssh), 53 (dns), 80/tcp, 443/tcp, 123/udp (ntp) |
| out | 465/tcp, 587/tcp (smtp), 993/tcp (imap) |

### Upgrading from the Ubuntu/caddy based role (<= 29)

The role was rewritten for Debian 13 with nginx. Variables were renamed:

| old | new |
| --- | --- |
| `ubuntu_nextcloud_user` | `nextcloud_system_user` |
| `ubuntu_nextcloud_user_ssh_key_location` | `nextcloud_system_user_ssh_key` |
| `lets_encrypt_mail` | `nextcloud_letsencrypt_mail` |
| `mariadb_root_password` | removed (unix_socket auth) |
| `caddy_version` | removed (nginx from Debian) |
| `install_talk`, `install_media`, `install_redis` | `nextcloud_install_*` |
| `php_fpm`, `opcache.interned_strings_buffer` | `nextcloud_php_fpm`, `nextcloud_opcache_interned_strings_buffer` |
| `innodb_buffer_pool_size`, `remove_unused_authtokens_after_days` | `nextcloud_*` |
| `os_auditd_max_log_file_action`, `ssh_allow_users`, `ssh_max_auth_retries` | `nextcloud_*` |
| `ssh_kex`, `ssh_macs`, `ssh_ciphers` | removed, `devsec.hardening` defaults are used |
