# Php-fpm 設定

On the file search listen =, comment ...sock and add 127.0.0.1:9000

* /etc/php/7.0/fpm/pool.d/www.conf
```
;listen = /var/run/php5-fpm.sock
listen = 127.0.0.1:9000

```