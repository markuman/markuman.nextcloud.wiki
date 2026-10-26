## `markuman.nextcloud.user_info`

List all users or get the details of one user. Requires admin or subadmin privileges. Supports check mode.

| option | |
| --- | --- |
| `username` / `user_id` | user id for details. When omitted, all users are listed |

```yml
- name: all users
  markuman.nextcloud.user_info:
  register: out

- name: details of the first user
  markuman.nextcloud.user_info:
    username: "{{ out.users[0] }}"
  register: out

- name: show groups and quota
  ansible.builtin.debug:
    msg: "{{ out.user_data.groups }} / {{ out.user_data.quota }}"
```

| return | |
| --- | --- |
| `users` | list of user ids. With `username` only this user, or `[]` if it does not exist |
| `user_data` | details of `username`, e.g. `enabled`, `groups`, `quota`, `email`. `{}` without `username` or if the user does not exist |
