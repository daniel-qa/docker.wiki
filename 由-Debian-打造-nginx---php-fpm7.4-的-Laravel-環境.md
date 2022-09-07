https://andjey.info/how-to-install-nginx-and-php-7-4-on-debian-10/

# 由 Debian 打造 nginx + php-fpm7.4 的 Laravel 環境

### [Dockerfie](https://github.com/daniel-qa/docker/blob/master/%E7%94%B1%20Debian%20%E6%89%93%E9%80%A0%20nginx%20%2B%20php-fpm7.4%20%E7%9A%84%20Laravel%20%E7%92%B0%E5%A2%83/Dockerfile/Dockerfile)


## 設定檔
[default](https://github.com/daniel-qa/docker/blob/master/%E7%94%B1%20Debian%20%E6%89%93%E9%80%A0%20nginx%20%2B%20php-fpm7.4%20%E7%9A%84%20Laravel%20%E7%92%B0%E5%A2%83/%E8%A8%AD%E5%AE%9A%E6%AA%94/default)



## 權限角色
以下的設定，只有在 master  process 為 nginx 時，才需要
(針對 web 資料夾的存取存取)
如果 Master Process 的使用者為 root，則不需要再特別設定
( root 具有最高權限)

```
# Add nginx to www-data group
RUN sudo usermod -a -G www-data nginx
# Change owner of directory to www-data
RUN sudo chown -R www-data /var/www
```