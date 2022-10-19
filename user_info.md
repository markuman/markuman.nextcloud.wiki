## `markuman.nextcloud.user_info`

List all nextcloud users.

```yml
- name: get nc users
  markuman.nextcloud.user_info:
  register: out

- debug: msg="{{ out.users }}"

- name: get detailed info about a single user
  markuman.nextcloud.user_info:
    username: "{{ out.users[0] }}"
  register: out

- debug: msg="{{ out }}"
```
