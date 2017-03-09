## 安装certbot
```
sudo apt-get install certbot
```  
下面的教程根据Ubuntu16.04 nginx+php 的配置，你可以在certbot上找到你的系统需要的配置，但是基本差不多。

## 第一步配置nginx  
这里在80端口配置以下就可以了
```
 location ^~ /.well-known/acme-challenge/ {
                default_type "text/plain";
                root     /usr/share/nginx/html;
        }

        location = /.well-known/acme-challenge/ {
                return 404;
        }
```
记得重启服务`sudo service nginx restart`        
## 开始获取证书
```
letsencrypt certonly --webroot -w /usr/share/nginx/html/ -d wukonghr.com
```  
## 第二步配置nginx
在配置文件中最下面有个`#https server{}`
```
server {
       listen 443;
       #需要多个域名配置的话下面只需要保留一个
       listen [::]:443 ssl ipv6only=on;
       #server name
       server_name your-project-name.com;

       root your-project-dir;
       index index.html index.htm index.php;

       ssl on;
       ssl_certificate /etc/letsencrypt/live/your-domain/fullchain.pem;
       ssl_certificate_key /etc/letsencrypt/live/your-domain/privkey.pem;

       ssl_session_timeout 5m;

       ssl_protocols SSLv3 TLSv1 TLSv1.1 TLSv1.2;
       ssl_ciphers "HIGH:!aNULL:!MD5 or HIGH:!aNULL:!MD5:!3DES";
       ssl_prefer_server_ciphers on;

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
}
```
记得重启服务`sudo service nginx restart`    
## 使得80端口跳转到433端口  
```
index index.html index.php index.htm;
return 301 https://wukonghr.com/;
```



