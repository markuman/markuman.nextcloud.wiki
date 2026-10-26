## `markuman.nextcloud.info`

Version and capabilities of the nextcloud server. Supports check mode.

```yml
- name: server info
  markuman.nextcloud.info:
  register: out

- name: show the version
  ansible.builtin.debug:
    msg: "{{ out.nextcloud.version.string }}"
```

```json
"nextcloud": {
    "version": {"major": 35, "minor": 0, "micro": 1, "string": "35.0.1"},
    "capabilities": {}
}
```

`capabilities` contains the capabilities of all enabled apps, e.g. `spreed` or `password_policy`.
