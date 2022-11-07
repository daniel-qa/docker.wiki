* [ADD](https://docs.docker.com/engine/reference/builder/#add)
```
ADD [--chown=<user>:<group>] [--checksum=<checksum>] <src>... <dest>
ADD [--chown=<user>:<group>] ["<src>",... "<dest>"]
```
* ex
```
ADD web.tar /var/www

ADD --chown=www-data:www-data web.tar /var/www


```


***
#### 安裝 NVM
```
#ENV NODE_VERSION=16.13.0
ENV NODE_VERSION=11.15.0

RUN apt install -y curl
RUN curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.39.0/install.sh | bash
ENV NVM_DIR=/root/.nvm
RUN . "$NVM_DIR/nvm.sh" && nvm install ${NODE_VERSION}
RUN . "$NVM_DIR/nvm.sh" && nvm use v${NODE_VERSION}
RUN . "$NVM_DIR/nvm.sh" && nvm alias default v${NODE_VERSION}
ENV PATH="/root/.nvm/versions/node/v${NODE_VERSION}/bin/:${PATH}"
```
p.s 注意，nvm不是一个bash命令，它是一个别名。如果你依赖于$PATH，这可能会把你搞砸。

### 執行 nvm 命令
在開發時，基於 Node 所開發的軟體越來越多，而有些軟體會因為每個用戶所安裝的 Node 版本不同造成無法正常被執行的情況，這時候我們就可以透過 nvm 來管理與版本切換。

### 執行 npm 命令
npm（全稱 Node Package Manager，即「node套件管理器」）是[Node.js](https://zh.wikipedia.org/wiki/Node.js)預設的、用JavaScript(https://zh.wikipedia.org/wiki/JavaScript)編寫的軟體套件管理系統

* 获取当前设置的全局目录
```
npm config get prefix  
```
輸出通常會像這樣的位置
```
/root/.nvm/versions/node/v11.15.0/bin/npm
```
