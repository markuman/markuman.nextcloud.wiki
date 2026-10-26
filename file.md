## `markuman.nextcloud.file`

Download, upload and delete files with WebDAV. Supports check mode.

| option | |
| --- | --- |
| `mode` | `get`, `put` or `delete` |
| `source` / `src` | `get`, `delete`: path in nextcloud. `put`: local file |
| `destination` / `dest` | `get`: local file. `put`: path in nextcloud |
| `overwrite` | what happens if the destination exists, see below. Aliases `force`, `overwritten` |
| `delete_recursively` | required to delete a folder, default `false` |

| `overwrite` | |
| --- | --- |
| `always` (default) | always transfer |
| `never` | only transfer if the destination does not exist |
| `different` | transfer if the sha256sum differs. The remote file is streamed to calculate it, so this costs a download |
| `different_size` | transfer if the size differs |

Downloads are streamed to disk and moved into place atomically. Uploads into a missing folder fail.

```yml
- name: download a file
  markuman.nextcloud.file:
    mode: get
    src: Photos/anythingeverything.jpg
    dest: /tmp/anythingeverything.jpg

- name: upload a file if it changed
  markuman.nextcloud.file:
    mode: put
    src: /etc/hosts
    dest: backup/hosts
    overwrite: different

- name: delete a file
  markuman.nextcloud.file:
    mode: delete
    src: bla.docx

- name: delete a folder
  markuman.nextcloud.file:
    mode: delete
    src: old_stuff
    delete_recursively: true
```

Returns `file` (`source`, `destination`, `mode`) and a human readable `message`.
