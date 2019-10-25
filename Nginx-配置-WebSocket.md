```conf
server {  
    listen 443 ssl;  
    server_name websocks;  

    root html;  
    ssl_certificate   /path/to/websocks.pem;  
    ssl_certificate_key  /path/to/websocks.key;  
    ssl_session_timeout 5m;  
    ssl_ciphers ECDHE-RSA-AES128-GCM-SHA256:ECDHE:ECDH:AES:HIGH:!NULL:!aNULL:!MD5:!ADH:!RC4;  
    ssl_protocols TLSv1 TLSv1.1 TLSv1.2 SSLv2 SSLv3;  
    ssl_prefer_server_ciphers on;  
    location / {
                proxy_pass http://127.0.0.1:8765;     
                proxy_set_header Host $http_host;  
                proxy_http_version 1.1;  
                proxy_set_header Upgrade $http_upgrade;  
                proxy_set_header Connection "upgrade";  
    }  
}  
```
