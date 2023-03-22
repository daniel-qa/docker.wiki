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
