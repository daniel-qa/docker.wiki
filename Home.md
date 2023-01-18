* [https://docs.docker.com/reference/](https://docs.docker.com/reference/)

## [Dockerfile](https://github.com/daniel-qa/docker/wiki/Dockerfile)
* [Dockerfile 命令](https://github.com/daniel-qa/docker/wiki/Dockerfile-%E5%91%BD%E4%BB%A4)


## Docker 命令
* [匯出 Images](https://github.com/daniel-qa/docker/wiki/%E5%8C%AF%E5%87%BA-Images)

* [Docker 指令](https://github.com/daniel-qa/docker/blob/master/command/container_cmd.md)

* [Dockerfile](https://github.com/daniel-qa/docker/wiki/Dockerfile)

 > * [安裝 NVM ](https://github.com/daniel-qa/docker/wiki/Install-node-in-Dockerfile)

> * [增加使用者](https://github.com/daniel-qa/docker/wiki/Dockerfile-%E5%A2%9E%E5%8A%A0%E4%BD%BF%E7%94%A8%E8%80%85)

> * 重新Build  :   **docker build --no-cache**
```
docker build -t=$(IMAGE):$(VERSION) --no-cache .

docker build  -t sokcloud_debian_laravel:latest_1102  --no-cache .
```

```
# 基础镜像
FROM ubuntu:16.04

# build参数
ARG user=test

# 安装依赖
RUN apt-get update && apt-get install -y sudo 

# 添加用户：赋予sudo权限，指定密码
RUN useradd --create-home --no-log-init --shell /bin/bash ${user} \
    && adduser ${user} sudo \
    && echo "${user}:1" | chpasswd

# 改变用户的UID和GID
# RUN usermod -u 1000 ${user} && usermod -G 1000 ${user}

# 指定容器起来的工作目录
WORKDIR /home/${user}

# 指定容器起来的登录用户
USER ${user}

# RUN是构建时执行
RUN echo "${user}" > world.txt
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