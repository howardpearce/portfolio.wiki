# Introduction
I am using Nginx to host my portfolio since it is a commonly used and supported web hosting platform. I am using simple configuration rules for Angular

## Nginx configuration
After installing Nginx using the command `sudo apt install nginx`, I had to create new a new configuration file. I created `/etc/enginx/conf.d/portfolio.conf` and it is automatically used. I then added the following configuration:

    # /etc/nginx/conf.d/portfolio.conf

    server {
         server_name howardpearce.ca;
         root /srv/portfolio;
         location / {
                 try_files $uri $uri/ /index.html;
         }
    }

After installing [Certbot](https://github.com/strigiforme/portfolio/wiki/Hardware-Configuration#software-additions), this configuration file will change to support HTTPS as well (Certbot automatically adds this):

    # /etc/nginx/conf.d/portfolio.conf

    server {
            server_name howardpearce.ca;
            root /srv/portfolio;
            location / {
                    try_files $uri $uri/ /index.html;
            }

        listen 443 ssl; # managed by Certbot
        ssl_certificate /etc/letsencrypt/live/howardpearce.ca/fullchain.pem; # managed by Certbot
        ssl_certificate_key /etc/letsencrypt/live/howardpearce.ca/privkey.pem; # managed by Certbot
        include /etc/letsencrypt/options-ssl-nginx.conf; # managed by Certbot
        ssl_dhparam /etc/letsencrypt/ssl-dhparams.pem; # managed by Certbot

    }


    server {
        if ($host = howardpearce.ca) {
            return 301 https://$host$request_uri;
        } # managed by Certbot


            listen 80;
            server_name howardpearce.ca;
        return 404; # managed by Certbot
    }

