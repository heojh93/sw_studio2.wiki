## 비록 실패했으나 다음과 같은 시도를 하였다!

> https://github.com/naver/nbase-arc/blob/master/doc/quick-start.md의 과정을 따라가고자 노력했고, 멀티 노드 구성을 위해서 zookeeper가 여러 서버로 구성되어야 할 것이라고 판단했다.  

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

