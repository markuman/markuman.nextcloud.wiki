# markuman.nextcloud

Ansible collection for Nextcloud.

* **modules and plugins** - automate your Nextcloud through its APIs, no ssh required
* **[install role](install-role)** - set up Nextcloud on Debian 13 with nginx and ModSecurity, ssh required. [security](security) explains why it is more paranoid than the rest

## Install

```sh
# galaxy
ansible-galaxy collection install markuman.nextcloud

# git
ansible-galaxy collection install git+https://github.com/markuman/markuman.nextcloud.git
```

Requirements:

* ansible-core >= 2.17
* python3 with `requests`
* `pysodium`, only for passwords with client side encryption (`cse_password`)

## Connection

All modules and plugins share the same connection options. Every option can also be set as an env variable.

| option | env | |
| --- | --- | --- |
| `host` | `NEXTCLOUD_HOST` | `cloud.example.com`, `localhost:8443` or a full base url like `https://example.com/nextcloud` |
| `user` | `NEXTCLOUD_USER` | |
| `api_token` | `NEXTCLOUD_TOKEN` | app password of `user`, alias `access_token` |
| `ssl_mode` | `NEXTCLOUD_SSL_MODE` | `https` (default), `http` or `skip` (https without certificate validation) |

All modules are part of the action group `markuman.nextcloud.nextcloud`:

```yml
- hosts: localhost
  module_defaults:
    group/markuman.nextcloud.nextcloud:
      host: cloud.example.com
      user: ansible
      api_token: "{{ app_password }}"
  tasks:
    - markuman.nextcloud.file:
        mode: put
        src: /etc/hosts
        dest: hosts
```

`module_defaults` don't apply to lookup and callback plugins. Pass the options directly or use the env variables.

## Content

### Modules

| module | |
| --- | --- |
| [`file`](file) | download, upload and delete files |
| [`file_info`](file_info) | properties of a file or folder |
| [`info`](info) | version and capabilities of the server |
| [`talk`](talk) | post a message to a talk conversation |
| [`user`](user) | enable or disable users |
| [`user_info`](user_info) | list users or details of one user |
| [`password`](password) | create, update and delete passwords of the [passwords app](https://apps.nextcloud.com/apps/passwords) |
| [`password_info`](password_info) | read passwords of the passwords app |
| [`s3_bucket`](s3_bucket) | create and delete buckets and access keys of the [S3 API app](https://apps.nextcloud.com/apps/s3_api) |
| [`s3_bucket_info`](s3_bucket_info) | list buckets and access keys of the S3 API app |

### Lookup plugins

| lookup | |
| --- | --- |
| [`passwords`](passwords) | read passwords of the passwords app |
| [`generate_password`](generate_password) | let the passwords app generate a password |
| [`s3_buckets`](s3_buckets) | names of all buckets of the S3 API app |

### Callback plugins

| callback | |
| --- | --- |
| [`talk`](callback_talk) | post the task results of a playbook to a talk conversation |

### Roles

| role | |
| --- | --- |
| [`nextcloud`](install-role) | install Nextcloud on Debian 13 |

Every module and plugin has its full documentation in `ansible-doc`, e.g. `ansible-doc markuman.nextcloud.s3_bucket`.

## Development

See [development](development).
