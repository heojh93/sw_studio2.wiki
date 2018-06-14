###  Arcus를 통한 비트 연산(app.py)  
<br/>  

**실험계기** : [LINE 소셜네트워크의 타임라인 구성](http://d2.naver.com/helloworld/809802)이 어떤식으로 이루어지는지 직접 해보고 싶어서 Arcus를 통해 비트연산을 수행해 보았다.  
<br/>  

**과정** : arcus_python_client의 `btree_eflag` API를 사용하였다. Arcus를 통한 비트연산은 0x0000과 같이 '0x' 뒤에 4개의 숫자가 붙지 않을 때 연산이 제대로 되지 않는다는 문제를 발견하였고, 이와 관련된 내용을 [커밋](https://github.com/naver/arcus-python2-client/pull/2)하였다.  
<br/>  

**결과** : 다음은 각각 8bit의 flag를 가지고 있는 element중, 오른쪽으로 부터 1,3 번 비트를 모두 가지고 있지 않은 element를 뽑아내는 실행화면이다.

![bit](https://github.com/heojh93/sw_studio2/blob/master/image_wiki/bit.png)
![bit_arcus](https://github.com/heojh93/sw_studio2/blob/master/image_wiki/bit_arcus.png)