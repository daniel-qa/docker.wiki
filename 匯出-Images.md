https://docs.docker.com/engine/reference/commandline/save/

* docker 镜像导入导出
```
docker save ubuntu:v1 > ubuntu.tar
docker load -i ubuntu.tar

```


* Save an image to a tar.gz file using gzip
```
docker save myimage:latest | gzip > myimage_latest.tar.gz
```



