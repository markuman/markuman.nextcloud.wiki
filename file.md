## `markuman.nextcloud.file`


The `file` module supports also `access_token` as an alias for `api_token`, to be closer on ansible S3 module.

**mode: get**
```yml
- name: fetch file from nextcloud
  markuman.nextcloud.file:
    mode: get
    src: anythingeverything.jpg
    dest: /tmp/anythingeverything.jpg
    overwritten: different # 'always' is the default. 'never' is an option too.
```

**mode: delete**

CAUTION ⚠ removes files and folders - recursive!

```yml
- name: delete file on nextcloud
  markuman.nextcloud.file:
    mode: delete
    src: bla.docx
```

**mode: put**

```yml
- name: upload file on nextcloud
  markuman.nextcloud.file:
    mode: put
    src: /tmp/testtt.jpg
    dest: testtt.jpg
```