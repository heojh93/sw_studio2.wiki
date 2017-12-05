1. [Arcus 설치 및 구현](Arcus 설치 및 구현)
2. Flask 이용한 DB & cache cloud (Arcus) 연결
    * [requirement](requirement)
    * 데이터 구성 방법
3. 실행
    * arcus 서버 열기  
        `docker start arcus-admin arcus-memcached-1 arcus-memcached-2 arcus-memcached-3 mysql nbase`
    * python app.py
    * localhost:5000 접속 

4. Ngrinder 테스트
    * Ngrinder Controller 설치 (Docker)
    * `docker run --name=ngrinder_controller -d -v ~/.ngrinder:/root/.ngrinder -p 8080:80 -p 16001:16001 -p 12000-12009:12000-12009 ngrinder/controller:3.3`