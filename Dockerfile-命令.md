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
* 获取当前设置的全局目录
```
npm config get prefix  
```
輸出通常會像這樣的位置
```
/root/.nvm/versions/node/v16.13.0/bin/npm
```
