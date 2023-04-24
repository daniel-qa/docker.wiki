* [https://docs.docker.com/reference/](https://docs.docker.com/reference/)

### Docker run
* 範例 1 

Host port: Container port

```
docker run -it --name mynginx -p 80:80  debian_laravel:latest  /start.sh
```
> -it 才能 keep 住

* start.sh
```
#!/bin/bash
service nginx start
/etc/init.d/php7.4-fpm start
/bin/bash
```

* 範例 2
```
 docker run -a stdin -a stdout -i -t ubuntu /bin/bash
 docker run -a stdin -a stdout -a stderr ubuntu /bin/ls
```

## [Docker 網路](https://github.com/daniel-qa/docker/wiki/Docker-%E7%B6%B2%E8%B7%AF)

## [Dockerfile](https://github.com/daniel-qa/docker/wiki/Dockerfile)
* [Dockerfile 命令](https://github.com/daniel-qa/docker/wiki/Dockerfile-%E5%91%BD%E4%BB%A4)


## Docker 命令
* [匯出 Images](https://github.com/daniel-qa/docker/wiki/%E5%8C%AF%E5%87%BA-Images)

* [Docker 指令](https://github.com/daniel-qa/docker/blob/master/command/container_cmd.md)

* [Dockerfile](https://github.com/daniel-qa/docker/wiki/Dockerfile)

 > * [安裝 Node.js](https://github.com/daniel-qa/docker/wiki/Install-Node.js-in-Dockerfile)
 
 > * [加入環境變數](https://github.com/daniel-qa/docker/wiki/%E5%8A%A0%E5%85%A5%E7%92%B0%E5%A2%83%E8%AE%8A%E6%95%B8)

> * [增加使用者](https://github.com/daniel-qa/docker/wiki/Dockerfile-%E5%A2%9E%E5%8A%A0%E4%BD%BF%E7%94%A8%E8%80%85)

> * 重新Build  :   **docker build --no-cache**
```
docker build -t=$(IMAGE):$(VERSION) --no-cache .

docker build  -t sokcloud_debian_laravel:latest_1102  --no-cache .
```

## 應用服務

* [Mysql](https://github.com/daniel-qa/docker/blob/master/mysql_db/run_docker_mysql.md)
* [Nginx](https://github.com/daniel-qa/docker/blob/master/%E6%87%89%E7%94%A8%E6%9C%8D%E5%8B%99/Nginx/nginx_demo.md) 
  * [Docker 建立 Nginx 基礎分享](https://github.com/daniel-qa/docker/blob/master/%E6%87%89%E7%94%A8%E6%9C%8D%E5%8B%99/Nginx/Docker%20%E5%BB%BA%E7%AB%8B%20Nginx%20%E5%9F%BA%E7%A4%8E%E5%88%86%E4%BA%AB.md)
  * [php-fpm 設定](https://github.com/daniel-qa/docker/wiki/Php-fpm-%E8%A8%AD%E5%AE%9A)
  * [Nginx 設定 php-fpm](https://github.com/daniel-qa/docker/wiki/Nginx-%E8%A8%AD%E5%AE%9A--Php-fpm)
  * [daemon off 說明](https://github.com/daniel-qa/docker/wiki/daemon-off-%E8%AA%AA%E6%98%8E)  
* Php-fpm 
```
   docker run --name php-fpm -p 9000:9000 -v D:\docker\nginx\www:/var/www/ -d php:7.4.24-fpm
```
* [redis](https://github.com/daniel-qa/docker/blob/master/%E6%87%89%E7%94%A8%E6%9C%8D%E5%8B%99/redis/note.md)