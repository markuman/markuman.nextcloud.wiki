## `markuman.nextcloud.s3_bucket_info`

List the buckets of `user` in the [S3 API app](https://apps.nextcloud.com/apps/s3_api) together with their access keys. Supports check mode.

* secret keys are never returned, the app shows them only once, when a key is created
* requires the s3_api app >= 1.7.0, fails if the app is not installed or not enabled for `user`

| option | |
| --- | --- |
| `name` / `bucket` | bucket name. When omitted, all buckets are returned |

```yml
- name: all buckets
  markuman.nextcloud.s3_bucket_info:
  register: out

- name: bucket names
  ansible.builtin.debug:
    msg: "{{ out.buckets | map(attribute='bucket_name') }}"

- name: keys of the backup bucket
  markuman.nextcloud.s3_bucket_info:
    name: backup
  register: out
```

```json
"buckets": [
    {
        "id": 3,
        "user_id": "alice",
        "bucket_name": "backup",
        "folder_path": "/S3/backup",
        "created_at": "2026-10-26T12:34:56+00:00",
        "access_keys": [
            {
                "id": 7,
                "bucket_id": 3,
                "access_key": "K3J9QZ8A1B2C3D4E5F6G",
                "permission": "readwrite",
                "label": "restic",
                "created_at": "2026-10-26T12:34:56+00:00"
            }
        ]
    }
],
"endpoint_url": "https://cloud.example.com/index.php/apps/s3_api/s3"
```

`buckets` is `[]` if `name` does not exist.
