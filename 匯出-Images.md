https://docs.docker.com/engine/reference/commandline/save/


* Save an image to a tar.gz file using gzip
```
  docker save myimage:latest | gzip > myimage_latest.tar.gz
``

#!/bin/bash
docker export BB7 > BB7_0902.tar
cat BB7_0902.tar | docker import - ubuntu:20.04.php7





