## `markuman.nextcloud.user`

Enable or disable users. Requires admin or subadmin privileges. Supports check mode and diff.

| option | |
| --- | --- |
| `username` / `user_id` | nextcloud user id |
| `enable` | `true` or `false`. When omitted, nothing is changed and only the user data is returned |

```yml
- name: disable someuser
  markuman.nextcloud.user:
    username: someuser
    enable: false
```

* fails if the user does not exist
* returns `user_data` with the details of the user after the change
