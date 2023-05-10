### Docker Network

Docker Network 支援多種網路模式，包括：

* **Bridge 模式**：這是 Docker **默認的網路模式**。在 Bridge 模式下，Docker 引擎會**建立一個虛擬的橋接器，將容器連接到主機上的物理網路**。**同一個 Bridge 網路的容器可以直接通信**，而且可以**通過指定的容器名稱進行連接**。

* **Host 模式**：在 Host 模式下，容器將直接使用主機系統的網路接口，而不會有獨立的網路命名空間。這樣容器就可以**直接使用主機的 IP 地址，並且不需要進行端口映射**。這種模式下容器的網路性能會比 Bridge 模式更好，但容器之間的隔離性會降低。

* **Overlay 模式**：Overlay 模式允許在跨主機的環境中建立容器之間的網路連接。這種模式適用於在不同主機上運行的容器需要互相溝通的場景，如 Docker Swarm 集群。Overlay 網路使用 VXLAN（Virtual Extensible LAN）技術實現容器之間的虛擬網路。

除了這些模式之外，Docker Network 還支援**自定義網路**，可以根據需求創建自己的網路配置。可以指定子網路、IP 範圍、網路驅動程式等，以滿足特定應用的需求。


使用 docker network create 命令創建一個自定義網路，並指定網路的名稱和參數。例如：
```
docker network create --subnet=172.18.0.0/16 mynetwork
```
在運行容器時，使用 --network 參數將容器連接到剛創建的自定義網路。例如：

```
docker run --network=mynetwork mycontainer
```
透過這些步驟，您可以建立一個自定義的網路環境，


***

* 查詢 docker 網路
```
docker network ls
```
* 查看指定網路詳細內容
```
docker inspect 網卡名稱
```