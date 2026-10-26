## `markuman.nextcloud.s3_bucket`

Create and delete buckets and access keys of the [S3 API app](https://apps.nextcloud.com/apps/s3_api). Supports check mode.

* a bucket is bound to a folder of `user`
* buckets and keys always belong to `user`, an admin cannot manage the buckets of other users. For admin provisioning use `occ s3api:bucket:create`
* requires the s3_api app >= 1.7.0, fails if the app is not installed or not enabled for `user`

| option | |
| --- | --- |
| `name` / `bucket` | bucket name, unique per user. 3 to 63 characters: lowercase alphanumeric, dots and hyphens |
| `state` | `present` (default) or `absent` |
| `folder` | folder of the bucket, e.g. `/S3/backup`. Only required to create the bucket |
| `create_folder` | create `folder` and its parents if missing, default `false` |
| `access_keys` / `keys` | list of keys, see below |
| `purge_keys` | delete all keys whose label is not in `access_keys`, including keys without label. Default `false` |

| `access_keys[]` | |
| --- | --- |
| `label` | required, identifies the key. Must be unique within the bucket |
| `permission` | `readonly` (default) or `readwrite` |
| `state` | `present` (default) or `absent` |

```yml
- name: bucket with a key for the backup client
  markuman.nextcloud.s3_bucket:
    name: backup
    folder: /S3/backup
    create_folder: true
    access_keys:
      - label: restic
        permission: readwrite
  register: bucket
  no_log: true

- name: store the secret in the passwords app
  markuman.nextcloud.password:
    name: s3-backup-restic
    username: "{{ item.access_key }}"
    password: "{{ item.secret_key }}"
    url: "{{ bucket.endpoint_url }}"
  loop: "{{ bucket.created_keys }}"
  no_log: true

- name: remove one key and all unknown keys
  markuman.nextcloud.s3_bucket:
    name: backup
    purge_keys: true
    access_keys:
      - label: restic
        permission: readwrite
      - label: old-laptop
        state: absent

- name: delete the bucket and its keys
  markuman.nextcloud.s3_bucket:
    name: backup
    state: absent
```

| return | |
| --- | --- |
| `bucket` | `id`, `user_id`, `bucket_name`, `folder_path`, `created_at`. `{}` after deletion |
| `access_keys` | all keys of the bucket after the run: `id`, `bucket_id`, `access_key`, `permission`, `label`, `created_at` |
| `created_keys` | keys created by this run, **including `secret_key`** |
| `deleted_keys` | keys deleted by this run |
| `endpoint_url` | S3 endpoint, e.g. `https://cloud.example.com/index.php/apps/s3_api/s3` |

### Things to know

* **secrets are shown once.** `secret_key` is only returned when the key is created. Use `no_log: true` and store it right away. A lost secret means: delete the key (`state: absent`) and create a new one.
* **keys are identified by label.** Re-runs don't create duplicate keys. If several keys share a label (e.g. created in the web UI), `present` fails and `absent` deletes all of them.
* **permission changes recreate the key.** The app cannot change a key, so the key is deleted and created again, with a new access key and secret.
* **buckets cannot be moved.** If the bucket exists with another `folder`, the module fails. Delete the bucket first, this also deletes its keys. If the folder is renamed or moved in nextcloud, the bucket follows it.
* **deleting a bucket keeps the folder** and its files.
* **folders must not overlap.** A bucket folder must not be inside or above another bucket folder of the same user.

### Use the key

```sh
AWS_ACCESS_KEY_ID=<access_key> AWS_SECRET_ACCESS_KEY=<secret_key> \
  aws s3 ls s3://backup --endpoint-url https://cloud.example.com/index.php/apps/s3_api/s3
```

See also [`s3_bucket_info`](s3_bucket_info) and the [`s3_buckets`](s3_buckets) lookup.
