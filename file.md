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

`different` is base on md5sum. In that case, the file will be downloaded, keep in memory for comparison and write to destination in case it's different.  
Therefore it might be not practical for very large files!

**mode: delete**

CAUTION ⚠ removes files and folders - recursive!

```yml
- name: delete file on nextcloud
  markuman.nextcloud.file:
    mode: delete
    src: bla.docx
```

**mode: put**

Currently there is no check if file exists. It will always overwrite the file!

```yml
- name: upload file on nextcloud
  markuman.nextcloud.file:
    mode: put
    src: /tmp/testtt.jpg
    dest: testtt.jpg
```