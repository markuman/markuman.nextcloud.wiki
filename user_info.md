## `markuman.nextcloud.user_info`

List all nextcloud users.

```yml
- name: get nc users
  markuman.nextcloud.user_info:
  register: out

- debug: msg="{{ out.users }}"
```
