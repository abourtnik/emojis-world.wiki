```
server {

	listen 80;

	server_name api.emojisworld.antonbourtnik.fr;

	#root /home/anton/www/api.emojisworld.io;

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

	location /v1 {
           proxy_pass http://localhost:3000;
           proxy_http_version 1.1;
           proxy_set_header Upgrade $http_upgrade;
           proxy_set_header Connection 'upgrade';
           proxy_set_header Host $host;
           proxy_cache_bypass $http_upgrade;
       }

	#return 301 https://api.emojisworld.antonbourtnik.fr;	
}
```