## Requirment

**Host 환경** : Ubuntu 14.04

**MySQL**  

* `docker pull mysql`
* `docker run -d -p 3306:3306 -e MYSQL_ROOT_PASSWORD=password --name=mysql mysql`

**Nbase**

* `docker run --name nbase -d -p 6000:6000 hyeongseok05/nbase-arc`

**Python Flask를 위해 필요한 라이브러리**

* `sudo apt-get install python python-pip python-mysqldb` 
* `sudo pip install mysql-connector==2.1.6 Flask kazoo`

**Hubblemon**

* `sudo apt-get install -y python3 python3-pip python-psutil python-rrdtool rrdtool librrd.dev django==1.9.6`
* `python3 -m pip install rrdtool kazoo psutil`
