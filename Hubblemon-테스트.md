### Hubblemon 테스트  
<br/>

**1.arcus-admin의 포트를 하나 열어줌 (ex.8000)**  
<br/>

**2. arcus-admin container에 hubblemon이동**  
`docker cp /hubblemon arcus-admin:/opt`  
<br/>
  
**3. 실행(start_hubble.sh)**  
> nohup python3 ./hubblemon/collect_server/run_server.py &  
> nohup python3 ./hubblemon/collect_server/run_listener.py &  
> nohup python3 ./hubblemon/collect_client/run_client.py &  
> nohup python3 ./hubblemon/manage.py runserver [IP]:[PORT]  

**4.결과**  
<br/>
studio-cloud의 memcache들을 hubblemon이 정확히 인식하고 있음을 볼 수 있다.
![hubblemon2](https://github.com/heojh93/sw_studio2/blob/master/image_wiki/hubblemon2.png)  
<br/>  
psutil로 arcus를 통한 system 자원 사용량을 확인할 수 있었다.
![hubblemon1](https://github.com/heojh93/sw_studio2/blob/master/image_wiki/hubblemon1.png)
<br/>  

**5. 한계**  
Hubblemon이 지원하는 여러 그래프들이 있는 것을 파악하였는데, 화면에 나타나지 않는 오류가 있었다. 현재 이유를 파악중에 있다.