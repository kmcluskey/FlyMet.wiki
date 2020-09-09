To check the gunicorn logs - including django logging
```
journalctl -u gunicorn --since today -f
```

To increase the timeout on the nginx - modify:
```
nano ./nginx/nginx.conf and/or /etc/gunicorn.d/gunicorn.py
```