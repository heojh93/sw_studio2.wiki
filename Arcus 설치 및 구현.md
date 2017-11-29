### Arcus 설치 및 구현 방법
설치 및 구현 방법은 되도록이면 root권한 또는 superuser상태에서 실행하는 것이 좋습니다.

이미 설치를 완료한 상태에서 호스트 상에서 컨테이너들이 stop된 경우,
```
docker start arcus-admin arcus-memcached-1 arcus-emecached-2 arcus-memcached-3 mysql nbase
```
을 실행한 뒤, [Step 10. Zookeeper 실행](Arcus 설치 및 구현md#step-10-zookeeper-실행)부터 진행하면 됩니다.

[Step 1. Git clone](Arcus 설치 및 구현.md#step-1-git-clone)

[Step 2. Container Image](Arcus 설치 및 구현.md#step-2-container-image)

[Step 3. Container 실행](Arcus 설치 및 구현.md#step-3-container-실행)

[Step 4. Container IP 확인 및 SSH 접속](Arcus 설치 및 구현.md#step-4-Container-ip-확인-및-ssh-접속)

[Step 5. Zookeeper 설정](Arcus 설치 및 구현.md#step-5-zookeeper-설정)

[Step 6. SSH Public Key 배포](Arcus 설치 및 구현.md#step-6-ssh-public-key-배포)

[Step 7. Cache Cloud 설정](Arcus 설치 및 구현.md#step-7-cache-cloud-설정)

[Step 8. Arcus 배포](Arcus 설치 및 구현.md#step-8-arcus-배포)

[Step 9. Zoopkeeper 앙상블 설정](Arcus 설치 및 구현.md#step-9-zookeeper-앙상블-설정)

[Step 10. Zookeeper 실행](Arcus 설치 및 구현.md#step-10-zookeeper-실행)

[Step 11. Zookeeper 상태 확인](Arcus 설치 및 구현.md#step-11-zookeeper-상태-확인)

[Step 12. Memcached 등록](Arcus 설치 및 구현.md#step-12-memcached-등록)

[Step 13. Memcached 실행](Arcus 설치 및 구현.md#step-13-memcached-실행)

[Step 14. Memcached 모니터링](Arcus 설치 및 구현.md#step-14-memcached-모니터링)


Arcus 구현하는 동안 사용한 명령을 중지하고 싶다면 다음을 참고하십시오.

[Arcus cache cloud 사용 중지](Arcus 설치 및 구현.md#arcus-cache-cloud-사용-중지)


### Step 1. Git clone

```
root@studio:~# git clone https://hconnect.hanyang.ac.kr/SW_studio2_2017/team7.git /opt/team7
```


### Step 2. Container Image
HostOS에서 Arcus Admin과 Memcached로 사용될 Container의 이미지를 만듭니다.

- Arcus Admin
```
root@studio:~# docker build --rm -t arcus-admin /opt/team7/arcus
```

- Memcached
```
root@studio:~# docker build --rm -t arcus-memcached /opt/team7/arcus-memcached
```


### Step 3. Container 실행
Arcus Admin으로 사용될 Container를 하나 생성하고, Memcached로 사용될 Container를 3개 생성합니다.

- Arcus Admin
```
root@studio:~# docker run -d --name="arcus-admin" -h "arcus" arcus-admin
```

- Memcached
```
root@studio:~# docker run -d --name="arcus-memcached-1" -h "memcached-1" arcus-memcached
root@studio:~# docker run -d --name="arcus-memcached-2" -h "memcached-2" arcus-memcached
root@studio:~# docker run -d --name="arcus-memcached-3" -h "memcached-3" arcus-memcached
```


### Step 4. Container IP 확인 및 SSH 접속
arcus-admin, arcus-memcached의 SSH 비밀번호는 "arcus"와 "memcached" 입니다.

```
root@studio:~# docker inspect -f '{{ .NetworkSettings.IPAddress }}' \
arcus-admin arcus-memcached-1 arcus-memcached-2 arcus-memcached-3
```

각각의 동작 수행시 [yes]를 입력하고 

'arcus-admin'의 비밀번호는 'arcus'이고, 'arcus-memcached'의 비밀번호는 'memcached'입니다.

```
root@studio:~# ssh `docker inspect -f '{{ .NetworkSettings.IPAddress }}' arcus-admin`
root@studio:~# ssh `docker inspect -f '{{ .NetworkSettings.IPAddress }}' arcus-memcached-1`
root@studio:~# ssh `docker inspect -f '{{ .NetworkSettings.IPAddress }}' arcus-memcached-2`
root@studio:~# ssh `docker inspect -f '{{ .NetworkSettings.IPAddress }}' arcus-memcached-3`
```


### Step 5. Zookeeper 설정
Arcus는 “scripts/arcus.sh”라는 쉘 스크립트를 사용 하여 관리 합니다.

이 스크립트를 사용할때 마다 -z 옵션을 사용하여야 하는데, 이 옵션은 zookeeper 서버 정보를 입력 받습니다.

관리할 서버가 많아지면 이것도 귀찮은 작업이 되므로, 해당 스크립트 내용중 “zklist”라는 변수에 관리할 zookeeper 서버 정보를 입력 하면, 매번 -z 옵션을 쓰지 않아도 됩니다.

“zklist” 변수의 기본값은 “127.0.0.1:2181″이며 “[ip or host]:[zookeeper port]” 형태로 수정 하시면 됩니다.

관리할 Zookeeper 서버가 많다면, zklist=”172.17.0.3:2181,172.17.0.4:2181,172.17.0.5:2181″ 와 같이 쉼표를 사용하여 추가 하면 됩니다.

```
root@arcus:/opt/arcus/scripts# sed -i 's/127.0.0.1:2181/172.17.0.3:2181,172.17.0.4:2181,172.17.0.5:2181/g' arcus.sh
```


### Step 6. SSH Public Key 배포
Memcached로 사용될 서버에 배포 합니다.

각각의 동작 수행시 [yes]를 입력하고 비밀 번호는 'memcached'입니다.

```
root@arcus:/opt/arcus/scripts# scp /root/.ssh/authorized_keys root@172.17.0.3:/root/.ssh
root@arcus:/opt/arcus/scripts# scp /root/.ssh/authorized_keys root@172.17.0.4:/root/.ssh
root@arcus:/opt/arcus/scripts# scp /root/.ssh/authorized_keys root@172.17.0.5:/root/.ssh
```

### Step 7. Cache Cloud 설정
conf 디렉토리에 json 형식으로 파일을 생성 하고, 내용에는 Memcached 서버 정보를 알맞게 추가 합니다.

(설정법은 Arcus Configuration File 를 참고하시기 바랍니다.)

하나의 서버에 두개의 Memcached를 실행 하도록 설정 하겠습니다.

```
root@arcus:/opt/arcus/scripts# vi conf/studio.json
{
    "serviceCode": "studio-cloud"
  , "servers": [
        { "hostname": "memcached-1", "ip": "172.17.0.3",
          "config": {
              "port"   : "11211"
          }
        }
      , { "hostname": "memcached-1", "ip": "172.17.0.3",
          "config": {
              "port"   : "11212"
          }
        }
      , { "hostname": "memcached-2", "ip": "172.17.0.4",
          "config": {
              "port"   : "11211"
          }
        }
      , { "hostname": "memcached-2", "ip": "172.17.0.4",
          "config": {
              "port"   : "11212"
          }
        }
      , { "hostname": "memcached-3", "ip": "172.17.0.5",
          "config": {
              "port"   : "11211"
          }
        }
      , { "hostname": "memcached-3", "ip": "172.17.0.5",
          "config": {
              "port"   : "11212"
          }
        }
    ]
  , "config": {
        "threads"    : "6"
      , "memlimit"   : "100"
      , "connections": "1000"
    }
}
```


### Step 8. Arcus 배포
이제 memcached-1, memcached-2, memcached-3 서버에 arcus를 배포 합니다.

사전에 netcat 유틸리티가 미리 설치가 되어 있어야 합니다.

```
root@arcus:/opt/arcus/scripts# ./arcus.sh deploy conf/studio.json
```


### Step 9. Zoopkeeper 앙상블 설정
Arcus에서 사용하는 Zookeeper 앙상블을 설정 합니다.

명령이 끝난 뒤에 Zookeeper는 Ephemeral node 즉, 장애 발생시 자동으로 node가 지워질수 있도록 설정 됩니다.

```
root@arcus:/opt/arcus/scripts# ./arcus.sh zookeeper init
```


### Step 10. Zookeeper 실행
등록 된 zookeeper 서버를 시작합니다.

```
root@arcus:/opt/arcus/scripts# ./arcus.sh zookeeper start
```


### Step 11. Zookeeper 상태 확인
정상적으로 실행 되었는지 확인 합니다.

```
root@arcus:/opt/arcus/scripts# ./arcus.sh zookeeper stat
```


### Step 12. Memcached 등록
Memcached 서버를 등록 합니다.

```
root@arcus:/opt/arcus/scripts# ./arcus.sh memcached register conf/studio.json
```


### Step 13. Memcached 실행
Dockerfile에서 설정한 memcached 사용자로 Memcached가 실행이 됩니다.

```
root@arcus:/opt/arcus/scripts# ./arcus.sh memcached start studio-cloud
```


### Step 14. Memcached 모니터링
Memcached의 상황을 확인 할수 있습니다.

```
root@arcus:/opt/arcus/scripts# ./arcus.sh memcached listall

OR

root@arcus:/opt/arcus/scripts# ./arcus.sh memcached list studio-cloud
```


### Arcus cache cloud 사용 중지

```
- stop all memcached processes
./arcus.sh memcached stop test-cloud

- unregister cache cloud from ZooKeeper
./arcus.sh memcached unregister test-cloud

- stop all ZooKeeper processes
./arcus.sh zookeeper stop
```