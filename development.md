## Development

Requirements:

* ansible-core, `requests`
* podman
* make
* the collections from `tests/requirements.yml`:

```sh
ansible-galaxy collection install -r tests/requirements.yml
```

| command | |
| --- | --- |
| `make sanity` | `ansible-test sanity` |
| `make lint` | `ansible-lint` |
| `make test` | module integration tests against the official nextcloud image |
| `make test-role` | install role in a Debian 13 systemd container + module integration tests against it |
| `make fullround` | all of the above, plus build and install of the collection |

The tests always run against the working copy, not against an installed collection.

## Integration tests

`make test` runs `tests/integration/targets/localhost.yml`:

1. start the official `nextcloud:35-apache` image with podman
2. enable https in apache (the passwords app requires it)
3. install the passwords, talk and s3_api apps and create a second user
4. run the test targets `info`, `user`, `file`, `passwords`, `talk` and `s3_bucket`
5. remove the container

Other nextcloud versions: `make test NEXTCLOUD_VERSION=34-apache`.
Keep the container for debugging: `-e keep_container=true`.

## Role tests

`make test-role` builds a Debian 13 systemd container, applies the role twice (the second run must not change anything)
and runs the module integration tests against it, through nginx and ModSecurity.

## CI

GitHub Actions run on every push, pull request and weekly:

* `ansible-test sanity` against ansible-core 2.17 to 2.22 and devel
* `ansible-lint`
* `make test`
* `make test-role`

## Changelog

Changes are tracked with [antsibull-changelog](https://github.com/ansible-community/antsibull-changelog) in `changelogs/changelog.yaml`.
