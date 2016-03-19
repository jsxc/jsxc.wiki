Enable the proxy pass in your Nginx vhost config

```
server {
        ...
        location /http-bind {
                proxy_pass http://127.0.0.1:5280;
                proxy_set_header Host $host;
                tcp_nodelay on;

        }
}
```
For more information on configuring OwnCloud on Nginx read https://doc.owncloud.org/server/8.0/admin_manual/installation/nginx_configuration.html