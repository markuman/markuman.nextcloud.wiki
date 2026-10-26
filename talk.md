## `markuman.nextcloud.talk`

Post a message to a talk conversation. In check mode no message is sent.

| option | |
| --- | --- |
| `msg` | the message |
| `channel` | token of the conversation, the last part of its url (`https://cloud.example.com/call/<token>`) |

```yml
- name: send hello
  markuman.nextcloud.talk:
    msg: Ho Hi from Ansible.
    channel: 8fyrb4ec
```

To post the results of a whole playbook, use the [talk callback](callback_talk).
