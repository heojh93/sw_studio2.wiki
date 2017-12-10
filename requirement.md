## Requirment  
<br/>

**1. Host 환경** : Ubuntu 14.04  
<br/>

**2. [Arcus 설치 및 구현](Arcus 설치 및 구현)**  
<br/>

**3. MySQL**  

* `docker pull mysql`
* `docker run -d -p 3306:3306 -e MYSQL_ROOT_PASSWORD=password --name=mysql mysql`  
<br/>

**4. Nbase**

* `docker run --name=nbase -d -p 6000:6000 hyeongseok05/nbase-arc`  
<br/>

**5. Python Flask 이용한 DB & cache cloud (Arcus) 연결**

* `sudo apt-get install python python-pip python-mysqldb` 
* `sudo pip install mysql-connector==2.1.6 Flask kazoo`  
<br/>

**6. Hubblemon**

* `sudo apt-get install -y python3 python3-pip python-psutil python-rrdtool rrdtool librrd.dev django==1.9.6`
* `python3 -m pip install rrdtool kazoo psutil`