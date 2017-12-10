1. [requirement](requirement)
2. 실행
    * arcus 서버 열기  
        `docker start arcus-admin arcus-memcached-1 arcus-memcached-2 arcus-memcached-3 mysql nbase`
    * app.py compare.py compare2.py 중 한개 실행
    * localhost:5000 접속 

3. [Arcus 사용](Arcus 사용)
    * bit 연산 사용

4. [스트레스 테스트](스트레스 테스트)  
    * ngrinder 이용

5. Hubblemon 테스트
    > nohup python3 ./hubblemon/collect_server/run_server.py &  
    > nohup python3 ./hubblemon/collect_server/run_listener.py &  
    > nohup python3 ./hubblemon/collect_client/run_client.py &  
    > nohup python3 ./hubblemon/manage.py runserver [IP]:[PORT] &  
