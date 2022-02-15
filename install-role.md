## `markuman.nextcloud`

This installation role supports only Ubuntu 20.04 LTS atm.  
Furthermore it depends on [`devsec.hardening`](https://github.com/dev-sec/ansible-collection-hardening) collection that is applied on
* ssh
* os
* nginx
* mariadb

Furthermore it setups UFW and a valid letsencrypt Certificate.

###### out of scope

This role does not cover
* Other distributions
* apache
* postgres
* nextcloud talk related (_coturn, high performance backend_)

### requirements

* ansible >= 2.9.10
* `devsec.hardening` collection

**hardware recommendations**

Basically 1 Core and 512MB are sufficient to serve a nextcloud. And it heavily depends on its usage if it is sufficient.  
However, using this role, you should at least provide
* 1 Core
* 2 GB Memory

...the more the better ;)


#### example


```yml
---
- hosts: my.cloud.tld
  become: yes

  vars:
    ubuntu_nextcloud_user: some_ssh_user
    ubuntu_nextcloud_user_ssh_key_location: https://github.com/markuman.keys
    
    nextcloud_fqdn: my.cloud.tld
    lets_encrypt_mail: my@cloud.tdl
    
    mariadb_root_password: some_random_mysql_root_pws
    nextcloud_db_password: some_random_nextcloud_database_password
    
    nextcloud_admin_user: admin
    nextcloud_admin_password: some_strong_password

  roles:
    - markuman.nextcloud
```