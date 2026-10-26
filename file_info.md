## `markuman.nextcloud.file_info`

Properties of a file or folder. Supports check mode.

| option | |
| --- | --- |
| `source` / `src` | file or folder in nextcloud |

```yml
- name: info about a folder
  markuman.nextcloud.file_info:
    source: Photos
  register: out
```

```json
"file_info": {
    "content_type": "inode/directory",
    "etag": "6720f9a3c1b5e",
    "favorite": 0,
    "file_id": 17,
    "href": "/remote.php/dav/files/ansible/Photos/",
    "last_modified": "Fri, 23 Jul 2021 10:20:19 GMT",
    "owner": "ansible",
    "size": 5656463,
    "source": "Photos"
}
```

* folders have the `content_type` `inode/directory`
* `file_info` is an empty dict if the file or folder does not exist
