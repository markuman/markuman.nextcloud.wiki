## `markuman.nextcloud.password_info`


| parameter | notes |
| --- | --- |
| `name` | the name of the password |
| `cse_password` | password for end to end encryption (_E2EE_) |


```yml
- name: look for one password
  markuman.nextcloud.password_info:
    name: ansible-test-01
  register: out

- name: fetch all passwords
  markuman.nextcloud.password_info:
  register: out
```
