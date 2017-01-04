## Methods

### HTTP Upload
Ejabberd:
```
@TODO
```

Prosody:
```
Component "localhost" "http_upload"
  http_external_url = "https://EXTERNAL_URL/"
```

Apache:
```
<VirtualHost *:443>
        ServerName EXTERNAL_URL
  
        ...

        <Location /upload/>
           # Allow cross site requests
           Header always set Access-Control-Allow-Origin "*"
           Header always set Access-Control-Allow-Headers "Content-Type"
           Header always set Access-Control-Allow-Methods "OPTIONS, PUT, GET"
        </Location>

        RewriteEngine On

        # modify status code of preflight request
        RewriteCond %{REQUEST_METHOD} OPTIONS
        RewriteRule ^(.*)$ $1 [R=200,L]

        SSLProxyEngine on

        # Just for testing
        #SSLProxyVerify none
        #SSLProxyCheckPeerCN off
        #SSLProxyCheckPeerName off
        #SSLProxyCheckPeerExpire off

        ProxyPass /upload/ https://localhost:5281/upload/
</VirtualHost>
```

### WebRTC data channel
