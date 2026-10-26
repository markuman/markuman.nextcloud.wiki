## lookup `markuman.nextcloud.generate_password`

Let the [passwords app](https://apps.nextcloud.com/apps/passwords) generate a random password.

Connection: options `host`, `user`, `api_token`, `ssl_mode` or the [env variables](Home#connection).

```yml
- name: generate a password
  ansible.builtin.set_fact:
    new_password: "{{ lookup('markuman.nextcloud.generate_password') }}"
```

To store a generated password right away, use the [`password`](password) module without `password`.
