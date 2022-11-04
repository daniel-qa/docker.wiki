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
```
npm config get prefix  # 获取当前设置的全局目录。
```
通常會像這樣
```
/root/.nvm/versions/node/v16.13.0/bin/npm
```
