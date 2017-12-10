1. [Arcus 설치 및 구현](Arcus 설치 및 구현)
2. Flask 이용한 DB & cache cloud (Arcus) 연결
    * [requirement](requirement)
    * 데이터 구성 방법
3. 실행
    * arcus 서버 열기  
        `docker start arcus-admin arcus-memcached-1 arcus-memcached-2 arcus-memcached-3 mysql nbase`
    * python app.py
    * localhost:5000 접속 

4. [Arcus 사용](Arcus 사용)
    * bit 연산 사용
    * 클라우드 캐시로 사용

5. [스트레스 테스트](스트레스 테스트)
    * Ngrinder Controller 설치  
    `docker run -d -v ~/ngrinder-controller:/opt/ngrinder-controller -p 80:80 -p 16001:16001 -p 12000-12009:12000-12009 --name=ngrinder-controller ngrinder/controller`
    * Ngrinder Agent 설치(controller ip : 172.17.0.8)  
    `docker run -v ~/ngrinder-agent:/opt/ngrinder-agent -d ngrinder/agent controller_ip:80`

6. Hubblemon 테스트
    > nohup python3 ./hubblemon/collect_server/run_server.py &  
    > nohup python3 ./hubblemon/collect_server/run_listener.py &  
    > nohup python3 ./hubblemon/collect_client/run_client.py &  
    > nohup python3 ./hubblemon/manage.py runserver [IP]:[PORT] &  
