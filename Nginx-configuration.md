```

upstream api_emojisworld_v1 {
        server localhost:8081;
}

upstream api_emojisworld_v2 {
        server localhost:8082;
}

server {

	listen 80;
	server_name api.emojisworld.io;
	root /home/anton/www/api.emojisworld.io;

	# Logs

	error_log /home/anton/logs/nginx/error_log;
	access_log /home/anton/logs/nginx/access_log;

	# For https (letsencrypt)

	location ~ /\.well-known/acme-challenge {
		allow all;
	}

	# All files begin by .

	location ~ /\. {
	        deny all;
		access_log off;
		log_not_found off;
	}
        
        # Favicon

        location ~ ^/(favicon.ico) {
               root /home/anton/www/api.emojisworld.io/v1;
        }

        # API versions

	location /v1 {
                proxy_pass http://api_emojisworld_v1;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection 'upgrade';
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_cache_bypass $http_upgrade;
        }

	location /v2 {
                proxy_pass http://api_emojisworld_v2;
                proxy_http_version 1.1;
                proxy_set_header Upgrade $http_upgrade;
                proxy_set_header Connection 'upgrade';
                proxy_set_header Host $host;
                proxy_set_header X-Real-IP $remote_addr;
                proxy_cache_bypass $http_upgrade;
        }

	return 301 https://api.emojisworld.io$request_uri;	
}


# HTTPS version

server {

    listen 443 ssl;
    server_name  api.emojisworld.io;
    root /home/anton/www/api.emojisworld.io;

    # Logs

    error_log /home/anton/logs/nginx/error_log;
    access_log /home/anton/logs/nginx/access_log;

    # For https (letsencrypt)

    location ~ /\.well-known/acme-challenge {
        allow all;
    }

    # All files begin by .

    location ~ /\. {
        deny all;
        access_log off;
        log_not_found off;
    }

     # Favicon

     location ~ ^/(favicon.ico) {
        root /home/anton/www/api.emojisworld.io/v1;
     }

    # API versions

    location /v1 {
        proxy_pass http://api_emojisworld_v1;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_cache_bypass $http_upgrade;
    }

    location /v2 {
        proxy_pass http://api_emojisworld_v2;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_cache_bypass $http_upgrade;
    }

    #SSL CONFIGURATION

    ssl on;
    ssl_certificate /etc/letsencrypt/live/api.emojisworld.io/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.emojisworld.io/privkey.pem;

    ssl_stapling on;
    ssl_stapling_verify on;
    ssl_trusted_certificate /etc/letsencrypt/live/api.emojisworld.io/fullchain.pem;

    # Google DNS, Open DNS, Dyn DNS
    resolver 8.8.8.8 8.8.4.4 208.67.222.222 208.67.220.220 216.146.35.35 216.146.36.36 valid=300s;
    resolver_timeout 3s;

   ####Session Tickets
   #Session Cache doit avoir la même valeur sur tous les blocs "server".
   ssl_session_cache shared:SSL:100m;
   ssl_session_timeout 24h;
   ssl_session_tickets on;
   # [ATTENTION] il faudra générer le ticket de session.
   ssl_session_ticket_key /etc/nginx/ssl/ticket.key;

   # [ATTENTION] Les paramètres Diffie-Helman doivent être générés
   ssl_dhparam /etc/nginx/ssl/dhparam4.pem;

   #ECDH Curve
   ssl_ecdh_curve secp384r1;
   ssl_protocols TLSv1 TLSv1.1 TLSv1.2;
   ssl_prefer_server_ciphers on;
   ssl_ciphers 'ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-AES256-GCM-SHA384:DHE-RSA-AES128-GCM-SHA256:DHE-DSS-AES128-GCM-SHA256:kEDH+AESGCM:ECDHE-RSA-AES128-SHA256:ECDHE-ECDSA-AES128-SHA256:ECDHE-RSA-AES128-SHA:ECDHE-ECDSA-AES128-SHA:ECDHE-RSA-AES256-SHA384:ECDHE-ECDSA-AES256-SHA384:ECDHE-RSA-AES256-SHA:ECDHE-ECDSA-AES256-SHA:DHE-RSA-AES128-SHA256:DHE-RSA-AES128-SHA:DHE-DSS-AES128-SHA256:DHE-RSA-AES256-SHA256:DHE-DSS-AES256-SHA:DHE-RSA-AES256-SHA:!aNULL:!eNULL:!EXPORT:!DES:!RC4:!3DES:!MD5:!PSK';

}
```