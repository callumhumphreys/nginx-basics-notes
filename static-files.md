# Static Files
```nginx
location /static/ {
  root /var/www;
  expires 30d;
}
