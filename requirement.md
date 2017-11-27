## Requirment

**Host 환경** : Ubuntu 14.04

**MySQL**  

* `docker pull mysql`
* `docker run -d -p 3306:3306 -e MYSQL_ROOT_PASSWORD=password --name=mysql mysql`


**Python Flask를 위해 필요한 라이브러리**

* `sudo apt-get install python python-pip python-mysqldb` 
* `sudo pip install mysql-connector==2.1.6 Flask kazoo`

