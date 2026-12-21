# Reverse Proxy
```nginx
location / {
  proxy_pass http://localhost:3000;
}
