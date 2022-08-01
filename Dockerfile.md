# Dockerfile

* Docker ARG 與 ENV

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