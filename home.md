1. [Arcus 설치 및 구현](Arcus 설치 및 구현)
2. Flask 이용한 DB & cache cloud (Arcus) 연결
    * [requirement](requirement)
    * 데이터 구성 방법
3. 실행
    * arcus 서버 열기  
        `docker start arcus-admin arcus-memcachd-1 arcus-memcached-2 arcus-memcached-3 mysql nbase`
    * python app.py
    * localhost:5000 접속 