快速打包一個環境
如果要快速打包一個環境的話，使用 export 是一個好的選擇。只要把檔案給人家，啟動後就能使用。跟 save 一樣的地方是，裡面所使用的映象檔，會是你打包當下的版本。

另外，由於 Export 所打包的容器檔案，裡面已經包含了整個 Ubuntu 的映象檔，所以不需要額外的映象檔案。但是，也因為他把映象檔都打成一包，所以，你也沒有辦法把 Ubuntu 抽掉，或是做置換的動作。
要這樣做的話，請用 Dockerfile 謝謝～

 impport_bb7.sh
#!/bin/bash
docker export BB7 > BB7_0902.tar
cat BB7_0902.tar | docker import - ubuntu:20.04.php7





