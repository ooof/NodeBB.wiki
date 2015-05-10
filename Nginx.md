server {
    listen          80;
    server_name     i.xxxxx.com;
    rewrite         ^ https://i.xxxxx.com$request_uri? permanent;
}

server {
    listen          443 ssl spdy;
    server_name     i.xxxxx.com;

    add_header      Strict-Transport-Security "max-age=31536000; includeSubdomains;";

    ssl on;
    ssl_certificate /etc/nginx/new.crt;
    ssl_certificate_key /etc/nginx/new.key;

    ssl_protocols       TLSv1.1 TLSv1.2;
    ssl_ciphers         FIPS@STRENGTH:!aNULL:!eNULL;
    ssl_prefer_server_ciphers on;

    ssl_stapling on;
    ssl_stapling_verify on;
    ssl_trusted_certificate /etc/nginx/new.crt;

    ssl_session_cache shared:SSL:1m;
    ssl_session_timeout 5m;

    location / {
        proxy_pass https://localhost:4567;
        proxy_redirect https://localhost:4567 https://$host/;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header Via "nginx";
        proxy_set_header X-NginX-Proxy true;

        # Socket.IO Support
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
    }
} 
