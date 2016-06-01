Welcome to the sdh wiki!

[깃허브 설명](http://blog.outsider.ne.kr/865)   
[C++ 레벨테스트](https://docs.google.com/document/d/1-ddbD80rE-7yzAHr5RLI-CG6MtLqj6zgSuZp4ekcKro/edit)

### 그림파일 IO 처리 및 Viewr 만들기, 난이도별 베리에이션 - 이거 만들자!
1. 간단한 Bitmap 처리(read/write/view), 단 쌩으로 해야됨
2. 커스텀 이미지 파일 처리( 뭐라도 준비해놔야겠넹 )  
( 커스텀 이미지의 난이도도 설정해야됨, 압축 or 비압축 손실 유무 bit 처리 결정등 )  
( 일단 진도를 좀 나가는게 더 잼있을 것 같으니 무압축 무손실에 32bit 포맷으로 ㄱㄱ )
3. 이미지 필터(조작) 같은거 해볼까? 가장 기초적인 알파블렌딩  
포토샵으로 보여주면 되겠다 :D => 그리고 실제 예제 프로그램으로..음 이건 내가 고딩때 만든걸 그대로 보여주는게 나을깡?
4. 커스텀파일 안에 있는 이미지파일 처리( 파일 패킹 + 이미지 프로세싱 )
5. 네트워크로 이미지 데이터를 보내서 viewing 처리  
( asio를 써야겠넹, 일단은 동기로! 추후 비동기로 업글 )  
이걸 베이스로, 추후 채팅을 만들면 되겠다

### 만들어보면 잼있을 만한 것들
* String 클래스
* RTTI 만들고 응용
* 간단한 채팅
* vector 클래스
* AI 오목두기
* 네트워크 3D 오목? or 체스? 여튼 요런거?
* shard_ptr 예제, 디버깅해서 Ref Count 보기, 순환참조 문제 디버깅
* renderer? 이건 아마 선형대수 몇개만 해도 한세월 걸릴것 같은뎅 

네트워크 처리는 boost asio를 써서 만들자, 이건 근데 그럼 내가 모듈을 만들어야 하잖아? 

흠 또 뭐가 있을까

**asio 설치 및 사용 방법을 갈켜주고, 알아서 채팅 만들기!! 를 과제로 하자 :D**

http://user.xmission.com/~legalize/book/preview/poster/pipeline-9.0.png

http://3dapi.com/blc/

Renderring
https://simonschreibt.de/gat/renderhell-book2/

http://www.rastertek.com/tutdx11.html

벡터 설명

http://mrw0119.tistory.com/12 

http://www.realtimerendering.com/blog/improved-graphics-transforms-demo/ 

Google students guide

https://www.google.com/about/careers/students/guide-to-technical-development.html