## lookup `markuman.nextcloud.s3_buckets`

Names of all buckets of `user` in the [S3 API app](https://apps.nextcloud.com/apps/s3_api).

| option | |
| --- | --- |
| `details` | `false` (default): bucket names. `true`: buckets with `id`, `user_id`, `bucket_name`, `folder_path`, `created_at` (without keys) |

Connection: options `host`, `user`, `api_token`, `ssl_mode` or the [env variables](Home#connection).
Fails if the s3_api app is not installed or not enabled for `user`.

Use `query()`, it always returns a list. `lookup()` joins the names with commas.

```yml
- name: bucket names
  ansible.builtin.debug:
    msg: "{{ query('markuman.nextcloud.s3_buckets') }}"
  # ['backup', 'files']

- name: delete all temporary buckets
  markuman.nextcloud.s3_bucket:
    name: "{{ item }}"
    state: absent
  loop: "{{ query('markuman.nextcloud.s3_buckets') | select('match', 'tmp-') }}"

- name: buckets with folders
  ansible.builtin.debug:
    msg: "{{ query('markuman.nextcloud.s3_buckets', details=true) | items2dict(key_name='bucket_name', value_name='folder_path') }}"
  # {'backup': '/S3/backup', 'files': '/S3/files'}
```

For the access keys of the buckets use [`s3_bucket_info`](s3_bucket_info).
