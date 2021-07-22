## lookup passwords


When `details=False`, only the password is returned.  
When `details=True`, the entire object is returned.

```yml
- name: Retrieve only Password with label "Stackoverflow"
  debug:
    var: lookup('markuman.nextcloud.passwords', 'Stackoverflow' , host='nextcloud.tld', user='ansible', api_token='some-token', details=False)
    
- name: Retrieve password with details with label "Stackoverflow"
  debug:
    var: lookup('markuman.nextcloud.passwords', 'Stackoverflow', details=True)
```