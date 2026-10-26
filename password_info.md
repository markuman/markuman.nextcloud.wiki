## `markuman.nextcloud.password_info`

Read passwords of the [passwords app](https://apps.nextcloud.com/apps/passwords) with all details. Supports check mode.

| option | |
| --- | --- |
| `name` | label of the password. When omitted, all passwords are returned |
| `cse_password` | password for client side encryption, requires `pysodium`. Env `NEXTCLOUD_CSE_PASSWORD` |

```yml
- name: one password
  markuman.nextcloud.password_info:
    name: my-database
  register: out

- name: show it
  ansible.builtin.debug:
    msg: "{{ out.password[0].password }}"

- name: all passwords
  markuman.nextcloud.password_info:
  register: out
```

Returns `password`, a list of matching passwords.
