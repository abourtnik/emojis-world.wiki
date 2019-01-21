**source:** https://www.elastic.co/guide/en/elasticsearch/reference/current/deb.html

# Import the Elasticsearch PGP Key

Download and install the public signing key:
```shell
wget -qO - https://artifacts.elastic.co/GPG-KEY-elasticsearch | sudo apt-key add
```

# Installing from the APT repository

You may need to install the `apt-transport-https` package on Debian before proceeding:
```shell
sudo apt-get install apt-transport-https
```

Save the repository definition to /etc/apt/sources.list.d/elastic-6.x.list:
```shell
echo "deb https://artifacts.elastic.co/packages/6.x/apt stable main" | sudo tee -a /etc/apt/sources.list.d/elastic-6.x.list
```

Dependencies:
```shell
sudo apt update 
sudo apt install openjdk-8-jdk-headless net-tools wget
```

You can install the Elasticsearch Debian package with:
```shell
sudo apt-get update && sudo apt-get install elasticsearch
```


# Running Elasticsearch with systemd

To configure Elasticsearch to start automatically when the system boots up, run the following commands:
```shell
sudo /bin/systemctl daemon-reload
sudo /bin/systemctl enable elasticsearch.service
```

Elasticsearch can be started and stopped as follows:
```shell
sudo systemctl start elasticsearch.service
sudo systemctl stop elasticsearch.service
```

Plugins Installation:
```shell
sudo /usr/share/elasticsearch/bin/elasticsearch-plugin install analysis-icu
sudo /usr/share/elasticsearch/bin/elasticsearch-plugin install ingest-geoip
sudo /usr/share/elasticsearch/bin/elasticsearch-plugin install ingest-user-agent
```


**source:** https://www.elastic.co/guide/en/kibana/current/deb.html


# Installation Kibana

You can install the Kibana Debian package with:
```shell
sudo apt-get update && sudo apt-get install kibana
```


# Running Kibana with systemd

To configure Kibana to start automatically when the system boots up, run the following commands:
```shell
sudo /bin/systemctl daemon-reload
sudo /bin/systemctl enable kibana.service
```

Kibana can be started and stopped as follows:
```shell
sudo systemctl start kibana.service
sudo systemctl stop kibana.service
```


# Security
Apache mods:
```shell
sudo a2enmod proxy_http
sudo a2enmod ssl
sudo a2enmod proxy
sudo a2enmod proxy_balancer
sudo a2enmod proxy_http
```
Generate password for specific Users:
```shell
sudo htpasswd -c /etc/apache2/.htpasswd User
```

Basic Auth Kibana, apache config:
```shell
sudo vim /etc/apache2/sites-available/kibana.conf
```

Edit:
```shell
<VirtualHost *:80>
    ServerName kibana.license.fr
        ProxyRequests Off
        ProxyPass / http://127.0.0.1:5601/
        ProxyPassReverse / http://127.0.0.1:5601/
        # Proxy
        <Proxy *>
                ## Auth
                AuthType Basic
                AuthName "Kibana"
                AuthUserFile /etc/apache2/.htpasswd
                Require valid-user
        </Proxy>
</VirtualHost>
```

Confs apache:
```shell
sudo a2ensite kibana.conf && sudo service apache2 restart
```
