# markuman.nextcloud

### Install

`ansible-galaxy collection install markuman.nextcloud`

##### requirements:

* ansible >= 2.9.10 


### Authentication

Every module and plugin supports the following parameters for authentication and communication with your nextcloud instance.

```yml
  module_defaults:
    markuman.nextcloud.file:
      host: localhost
      user: ansible
      api_token: nextcloud_collection
      ssl_mode: skip
```

However, `host`, `user` and `api_token` can also be set via ENV variable.

| **Ansible Parameter** | **ENV Variable** |
| --- | --- |
| `host` | `NEXTCLOUD_HOST` |
| `user` | `NEXTCLOUD_USER` |
| `api_token` | `NEXTCLOUD_TOKEN` |
| `ssl_mode` | `NEXTCLOUD_SSL_MODE` |


##### ssl_mode

`ssl_mode` parameters default value is `https`.  
* Possible values `https`, `http`, `skip` (_skips ssl verification_)

### Modules

* [`file`](file) - download, upload and delete files
* [`file_info`](file_info) - collect information about files and folders
* [`talk`](talk) - post messages in conversations
* [`user`](user) - enable/disable users
* [`user_info`](user_info) - list nextcloud users
* [`password`](password) - create, update and delete [passwords](https://apps.nextcloud.com/apps/passwords)
* [`password_info`](password_info) - read-out [passwords](https://apps.nextcloud.com/apps/passwords) details


### lookup plugins

* [`passwords`](passwords) - read-out [passwords](https://apps.nextcloud.com/apps/passwords)
* [`generate_password`](generate_password) - receive random generated random password from [passwords](https://apps.nextcloud.com/apps/passwords)


### callback plugins

* [`talk`](callback_talk) - writes playbook output to a nextcloud talk conversation

### Install Role

* Role [`markuman.nextcloud`](install-role) - to install nextcloud

## Developing / Testing / Hacking

* [development](development)
