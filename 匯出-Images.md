https://docs.docker.com/engine/reference/commandline/save/

*docker 镜像导入导出
```
docker save ubuntu:load>/root/ubuntu.tar
docker load<ubuntu.tar
```


* Save an image to a tar.gz file using gzip
```
docker save myimage:latest | gzip > myimage_latest.tar.gz
```



