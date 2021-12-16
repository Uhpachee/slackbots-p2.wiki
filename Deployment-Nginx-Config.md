at /etc/nginx/sites-available/slackbots-p2


server {
server_name coolermathgames.ml;

location / {
proxy_pass http://localhost:8081;
}

listen [::]:443 ssl ipv6only=on; # managed by Certbot
listen 443 ssl; # managed by Certbot
ssl_certificate /etc/letsencrypt/live/coolermathgames.ml/fullchain.pem; #>
ssl_certificate_key /etc/letsencrypt/live/coolermathgames.ml/privkey.pem;>
include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

}
server {
if ($host = coolermathgames.ml) {
return 301 https://$host$request_uri;
} # managed by Certbot


listen 80;
listen [::]:80;
server_name coolermathgames.ml;
return 404; # managed by Certbot

}