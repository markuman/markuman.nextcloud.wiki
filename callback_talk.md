Nextcloud Talk callback plugin supports all ENV variables of this collection plus `NEXTCLOUD_TALK_CALLBACK_CHANNEL`, that defines the conversation for callbacks.

```
ANSIBLE_CALLBACKS_ENABLED=markuman.nextcloud.talk \
NEXTCLOUD_SSL_MODE=https \
NEXTCLOUD_HOST=some_host \
NEXTCLOUD_USER=ansible \
NEXTCLOUD_TOKEN=nextcloud_collection \
NEXTCLOUD_TALK_CALLBACK_CHANNEL=jb6egcd4 \
ansible-playbook dev.yml
```

Benefits: You can instantly creating issues from failing tasks in Nextcloud Deck or Nextcloud Tasks from Talk.