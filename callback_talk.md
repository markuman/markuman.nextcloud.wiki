## callback `markuman.nextcloud.talk`

Posts the result of every task (`OK`, `FAILED`, `SKIPPED`, `UNREACHABLE`, ...) to a talk conversation.

* uses the [connection env variables](Home#connection) of the collection
* the conversation is set with `NEXTCLOUD_TALK_CALLBACK_CHANNEL` or in `ansible.cfg`
* errors are shown as warnings, they never break the playbook

```sh
ANSIBLE_CALLBACKS_ENABLED=markuman.nextcloud.talk \
NEXTCLOUD_HOST=cloud.example.com \
NEXTCLOUD_USER=ansible \
NEXTCLOUD_TOKEN=app_password \
NEXTCLOUD_TALK_CALLBACK_CHANNEL=jb6egcd4 \
ansible-playbook site.yml
```

```ini
# ansible.cfg
[defaults]
callbacks_enabled = markuman.nextcloud.talk

[callback_nextcloud_talk]
channel = jb6egcd4
```

From a failed task in talk, you can directly create a card in Deck or a task in Tasks.
