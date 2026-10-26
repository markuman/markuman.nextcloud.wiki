## lookup `markuman.nextcloud.passwords`

Read passwords of the [passwords app](https://apps.nextcloud.com/apps/passwords) by label.

| option | |
| --- | --- |
| `_terms` | one or more labels |
| `details` | `false` (default): only the password. `true`: the complete password object |
| `cse_password` | password for client side encryption, requires `pysodium`. Env `NEXTCLOUD_CSE_PASSWORD` |

Connection: options `host`, `user`, `api_token`, `ssl_mode` or the [env variables](Home#connection).

```yml
- name: a password
  ansible.builtin.debug:
    msg: "{{ lookup('markuman.nextcloud.passwords', 'Stackoverflow') }}"

- name: with all details and explicit connection
  ansible.builtin.debug:
    msg: >-
      {{ lookup('markuman.nextcloud.passwords', 'Stackoverflow', details=true,
                host='cloud.example.com', user='ansible', api_token=app_password) }}

- name: client side encrypted password
  ansible.builtin.debug:
    msg: "{{ lookup('markuman.nextcloud.passwords', 'ansible-test-01', cse_password=cse_password) }}"
```
