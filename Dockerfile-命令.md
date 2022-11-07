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
### 執行 nvm 命令

### 執行 npm 命令
npm（全稱 Node Package Manager，即「node套件管理器」）是[Node.js](https://zh.wikipedia.org/wiki/Node.js)預設的、用JavaScript(https://zh.wikipedia.org/wiki/JavaScript)編寫的軟體套件管理系統

* 获取当前设置的全局目录
```
npm config get prefix  
```
輸出通常會像這樣的位置
```
/root/.nvm/versions/node/v16.13.0/bin/npm
```
