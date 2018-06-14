### 비록 실패했으나 다음과 같은 시도를 하였다!

> https://github.com/naver/nbase-arc/blob/master/doc/quick-start.md 의 과정을 따라가고자 노력했고, 멀티 노드 구성을 위해서 zookeeper가 여러 서버로 구성되어야 할 것이라고 판단했다.  

1. zookeeper 서버 3개를 각각의 docker container에 올린 후, nbase docker container와 연결
    * git pull zookeeper
    * .../zookeeper/conf/zoo.cfg 수정  
(container의 IP주소를 이용)  
server.1=172.17.0.3:2888:3888  
server.2=172.17.0.4:2889:3889  
server.3=172.17.0.5:2890:3890  
    * dataDir Path에 "myid" file생성 후, 서버 번호 지정.
    * .../zookeeper/bin/zkServer.sh 를 이용하여 서버 실행 ...  ... ... 실패.
 
2. apt-get install zookeeper zookeeperd -y 이용함, 각각의 zookeeper 서버 3개 구성  ...   ...   ...  실패
3. nbase container 안에서 3개의 zookeeper 구성 및 연결
    * .../zookeeper/conf/zoo.cfg  
server.1=localhost:2888:3888  
server.2=localhost:2889:3889  
server.3=localhost:2390:3890   ...  ...  ...  실패

4. (1,2) 번의 경우에 docker network를 구성하여 다시 실행. ...   ....  ....   실패

## 주키퍼 연결 완료

다음 명령을 실행하면 주키퍼간 연결을 할 수 있다.

- 주키퍼 실행

```
$ docker run -d -p 2182:2181 --name zookeeper1 mosuka/docker-zookeeper:latest
$ ZOOKEEPER_1_CONTAINER_IP=$(docker inspect -f '{{ .NetworkSettings.IPAddress }}' zookeeper1)

$ docker run -d -p 2183:2181 --name zookeeper2 -e ZOOKEEPER_SEED_HOST=${ZOOKEEPER_1_CONTAINER_IP} mosuka/docker-zookeeper:latest
$ ZOOKEEPER_2_CONTAINER_IP=$(docker inspect -f '{{ .NetworkSettings.IPAddress }}' zookeeper2)

$ docker run -d -p 2184:2181 --name zookeeper3 -e ZOOKEEPER_SEED_HOST=${ZOOKEEPER_2_CONTAINER_IP} mosuka/docker-zookeeper:latest
$ ZOOKEEPER_3_CONTAINER_IP=$(docker inspect -f '{{ .NetworkSettings.IPAddress }}' zookeeper3)
```

- Host IP 설정

```
$ ZOOKEEPER_HOST_IP=${ZOOKEEPER_HOST_IP:-127.0.0.1}
$ ZOOKEEPER_1_HOST_PORT=$(docker inspect -f '{{ $port := index .NetworkSettings.Ports "2181/tcp" }}{{ range $port }}{{ .HostPort }}{{ end }}' zookeeper1)
$ ZOOKEEPER_2_HOST_PORT=$(docker inspect -f '{{ $port := index .NetworkSettings.Ports "2181/tcp" }}{{ range $port }}{{ .HostPort }}{{ end }}' zookeeper2)
$ ZOOKEEPER_3_HOST_PORT=$(docker inspect -f '{{ $port := index .NetworkSettings.Ports "2181/tcp" }}{{ range $port }}{{ .HostPort }}{{ end }}' zookeeper3)
```

- 주키퍼 연결

```
$ docker exec -i -t zookeeper1 ./zookeeper/bin/zkCli.sh -server localhost:2181 get /zookeeper/config
$ docker exec -i -t zookeeper2 ./zookeeper/bin/zkCli.sh -server localhost:2181 get /zookeeper/config
$ docker exec -i -t zookeeper3 ./zookeeper/bin/zkCli.sh -server localhost:2181 get /zookeeper/config
```

주키퍼 컨테이너에 들어가서

```
# ./zookeeper/bin/zkServer.sh status
```

를 실행하면

![image](https://github.com/heojh93/sw_studio2/blob/master/image_wiki/image.png)

첫 번째 주키퍼 컨테이너는 위의 그림처럼 "leader"가 뜬다.

![image2](https://github.com/heojh93/sw_studio2/blob/master/image_wiki/image2.png)

다른 주키퍼 컨테이너는 위의 그림처럼 "follower"가 뜬다.

따라서 주키퍼 연결이 완료되었다.



