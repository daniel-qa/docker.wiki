# Nginx 設定 Php-fpm
* 安裝php & php-fpm
```
 sudo apt-get install php7.2 php7.2-fpm 

 sudo apt-get install php php-fpm   ( 使用預設版本)
```

* 設定nginx的default
> /etc/nginx/sites-available/default  
* default
```
server {
    listen 80 default_server;
    listen [::]:80 default_server ipv6only=on;

    root /usr/share/nginx/html;
    index index.php index.html index.htm;

    server_name server_domain_name_or_IP;

    location / {
        try_files $uri $uri/ =404;
    }

    location ~ \.php$ {
        try_files $uri =404;
        fastcgi_split_path_info ^(.+\.php)(/.+)$;
        fastcgi_pass 127.0.0.1:9000;
        fastcgi_index index.php;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        include fastcgi_params;
    }
}
```

sites-avaiable/default





* 重啟
```
 sudo serice nginx restart 
```

***
*設定檔 
```
/etc/nginx/conf.d/default.conf
/etc/nginx/sites-available/default
```
