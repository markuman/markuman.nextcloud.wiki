## lookup generate_password

```yml
    - name: fetch generated password from nextcloud passwords
      debug:
        var: lookup('markuman.nextcloud.generate_password')
```