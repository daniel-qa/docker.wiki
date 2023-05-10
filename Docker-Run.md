```
docker run -it --rm -p9080:80  sokcloud_debian_laravel:v1
```

* Docker  -p -v

宿主:容器
```
docker run -t --name ies_test -i -p 5020:80 -p 5021:21 -p 5022:22 -v \ 
> /opt/lampp/htdocs/ies:/opt/lampp/htdocs/ \ 
> 0843a32d4b76 /bin/bash
```

第一行是Port對應:-p。
第二行是資料夾對應:-v。
宿主:容器。
最後是images ID。


***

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