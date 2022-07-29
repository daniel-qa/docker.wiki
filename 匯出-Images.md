https://docs.docker.com/engine/reference/commandline/save/


* Save one or more images to a tar archive (streamed to STDOUT by default)
```
 docker save [OPTIONS] IMAGE [IMAGE...]
``

#!/bin/bash
docker export BB7 > BB7_0902.tar
cat BB7_0902.tar | docker import - ubuntu:20.04.php7





