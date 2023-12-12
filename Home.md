# markuman.nextcloud

* [`markuman.nextcloud.nextcloud`](install-role) installation role 
    * install, maintain and administrate the nextcloud installation
    * ssh required
* `markuman.nextcloud` modules and lookup plugins 
    * bring up your nextcloud usage to the next level 🚀 
    * devops and automation
    * ssh not required

## Install

Latest release from galaxy.ansible.com

```
ansible-galaxy collection install markuman.nextcloud
```

Install from scm

```
ansible-galaxy collection install git+https://github.com/markuman/markuman.nextcloud
```


### requirements:

* ansible >= 2.9.10 
* python3
  * requests
  * pysodium (_passwords E2EE_)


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

Every parameter can also be set via an ENV variable.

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
