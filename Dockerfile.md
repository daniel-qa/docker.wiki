# Dockerfile

## [Multi-Stage Build](https://github.com/daniel-qa/docker/blob/master/Multi-Stage%20Build/Debian10_install_nginx_php-fpm)

## 安裝套件

### Install JAVA

```
FROM ubuntu
RUN DEBIAN_FRONTEND=noninteractive apt install default-jdk -y
# RUN sudo apt install default-jdk -y
```
> java -version


***
* DEBIAN_FRONTEND这个环境变量

 如果设置为”noninteractive”，你就可以直接运行命令，而无需向用户请求输入。
> 正确的做法 – 只为这个命令设置ENV变量
```
RUN DEBIAN_FRONTEND=noninteractive apt-get install -y python3
```
> 設置全域設定:不推薦的作法
```
ENV DEBIAN_FRONTEND=noninteractive
```

## Docker ARG 與 ENV
> ENV
```
ENV NODE_VER=node-v5.9.1-linux-armv7l
ADD ./${NODE_VER} /
```
ENV是在build的時候，可以定義一些變數，讓後面指令在執行時候可以參考...

> ARG
ARG在build時候是可以從外部以--build-arg帶入的變數，讓build的動作可結合外部的指令給定一些建構時候所需的參數...

![](https://github.com/daniel-qa/docker/blob/master/PIC/docker_environment_build_args.png)

* Dockerfile
```
ARG VAR_A 5
ENV VAR_B 6
```

* 不能在構建期間直接更改 ENV，除非透過下列間接給值的形式
```
# You can set VAR_A while building the image
# or leave it at the default
ARG VAR_A 5
# VAR_B gets the (overridden) value of VAR_A
ENV VAR_B $VAR_A

```
* ARG
> ARG 可以在實際 build 時，再設定
```
From resin/rpi-raspbian
ARG NODE_VER
ADD ./${NODE_VER:-node-v5.9.1-linux-armv7l} /
RUN ln -s /${NODE_VER} /node
ENV PATH=/node/bin:$PATH
CMD ["node"]
```

```
docker build --build-arg NODE_VER=node-v5.9.0-linux-armv7l .
```

* 改為使用 /bin/bash 的 shell 
> 因 dockerfile build 預設使用 /bin/sh 的 shell
```

RUN /bin/bash -c "source ~/.bashrc"

```
