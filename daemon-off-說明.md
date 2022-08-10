https://iter01.com/652195.html

* 結論
```
容器= 程式， 有且僅有一個前臺能持續執行的程式
nginx 預設是後臺守護程式的形式執行， nginx -g "daemon off;" 以前臺形式持續執行。
```

* 解說
```

為什麼要加 nginx -g "daemon off;"

這句話是什麼意思？

在常規的虛機上，nginx預設是以守護程式來執行的(daemon on)，在後臺默默提供服務，同時部署多個ngxin服務也不會相互干擾。

在容器環境，one container == one process，容器要能持續執行，

必須有且僅有一個前臺程式，所以對nginx程式容器化，需要將nginx轉為前後程式( daemon off)。

我們能順利執行docker run nginx，啟動容器並不退出，是因為
[nginx的官方映象Dockerfile]
(https://github.com/nginxinc/docker-nginx/blob/master/Dockerfile-alpine.template) 
已經指定 nginx -g "daemon off;"

再回到上文，為什麼此處指令碼中要加"nginx -g "daemon off;" 呢？

If you add a custom CMD in the Dockerfile, be sure to include -g daemon off;
 in the CMD in order for nginx to stay in the foreground, so that Docker can track the process properly 
(otherwise your container will stop immediately after starting)!

CMD在執行的shell指令碼["sh", "replace_api_url.sh"]，實際上是啟動shell程式來執行，
指令碼執行完，程式就會退出(此時nginx還是一攤死的物理檔案)，
所以我們要在指令碼內再新增nginx -g "daemon off;" 
將整個shell程式轉為前臺能持續執行的程式。

```