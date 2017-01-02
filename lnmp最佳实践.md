sudo apt-get update 
sudo apt-get install -y language-pack-en-base
//解决语言问题冲突

locale-gen en_US.UTF-8  
export LANG=en_US.UTF-8  
export LC_ALL=en_US.UTF-8  

sudo apt-get install git vim -y

sudo apt-get isntall php -y  
php -v

sudo apt-get install php7.0-mysql php7.0-fpm php7.0-curl php7.0-xml php7.0-mcrypt php7.0-json php7.0-gd php7.0-mbstring -y

sudo apt-get install mysql-server -y
mysql --verison
create database wukonghr default charset utf8mb4 collate utf8mb4_unicode_ci

sudo mysql_upgrade -u root -p
service mysql restart

sudo apt-get install nginx -y  
nginx -v

sudo vim /etc/php/7.0/fpm/pool.d/www.conf  
listen = /var/run/php/php7.0-fpm.sock

sudo vim /etc/php/7.0/fpm/php.ini  
/cgi.fix_pathinfo=1 改为0
```
sudo vim /etc/nginx/sites-available/default
	server {
        listen 80 default_server;
        listen [::]:80 default_server ipv6only=on;

        root /var/www/wukonghr/public;
        index index.html index.php index.htm;

        server_name 120.27.93.234;

        location / {
                try_files $uri $uri/ /index.php?$query_string;
        }

        location ~ \.php$ {
                try_files $uri /index.php =404;
                fastcgi_split_path_info ^(.+\.php)(/.+)$;
                fastcgi_pass unix:/var/run/php/php7.0-fpm.sock;
                fastcgi_index index.php;
                fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
                include fastcgi_params;
         }
        location ^~ /.well-known/acme-challenge/ {
                default_type "text/plain";
                root     /usr/share/nginx/html;
        }

        location = /.well-known/acme-challenge/ {
                return 404;
        }
}
```

sudo vim /etc/nginx/nginx.conf
```
//开启gzip
gzip on;
gzip_disable "msie6";
gzip_vary on;
gzip_proxied any;
gzip_comp_level 5;
gzip_min_length 256;
gzip_buffers 16 8k;
gzip_http_version 1.1;
gzip_types text/plain text/css application/json application/x-javascript
text/xml application/xml application/xml+rss text/javascript;
```
//为访问网站用户赋权
sudo chown -R www-data:www-data /var/www/wukonghr  
//为storage赋予写权限
sudo chmod -R 775 /var/www/wukonghr/storage  


sudo service nginx restart

sudo service php7.0-fpm restart