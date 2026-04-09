# Kibana 가이드

## ▶️ [YouTube 공식 설명 영상](https://www.youtube.com/watch?v=l2b04Sz8vTw&list=PLhLSfisesZItoCPKxNHhttGkCTgCrAW2I)
> 공식 영상 자료를 보면 이해하기 쉽게 잘 설명을 해주고 있다  
> GUI가 매우 잘 되어 있어 영상을 보지 않아도 몇 가지 건들어보면 이해할 수 있는 수준이긴 하다.  
> 하지만 다양한 기능들이 많이 존재하고 이것들도 익히기 위해서는 추가적인 공부가 필요할 듯 하다.    
> 공식 채널에 위 재생목록의 영상들 말고도 다양한 가이드 영상이 있으니 참고해보도록 하자  

## 💾 데이터 불러오기

데이터를 확인하기 위해서는 먼저 인덱스에 문서(document)들이 저장되어 있어야한다.  
그건 실습에서 다루기로 하고 여기서는 데이터를 확인하는 방법을 간단하게 다룰 것이다.  
자세한 설명은 `YOUTUBE 공식 설명 영상`을 보는 것을 추천한다.  

Kibana를 실행했으면 먼저 localhost:5601에 들어가보자  
<img width="815" height="501" alt="image" src="https://github.com/user-attachments/assets/16e95001-8e7f-4151-9b38-823acadbc8c7" />  

키바나가 우리를 반겨주고 있다 하지만 이 친구랑 인사할 시간이 없다.  
어서 사이드 바를 열어서 Discover에 들어가보자   

<img width="239" height="346" alt="image" src="https://github.com/user-attachments/assets/4c93bf14-5c26-4879-bddf-dd54e18e0017" />   

<img width="943" height="379" alt="image" src="https://github.com/user-attachments/assets/b75b233b-b579-4d51-a4e1-2acb0340ef05" />  

나는 데이터들이 잘 보이고 있지만 처음 접속하면 사실 이렇게 데이터가 나타나지 않는다.  

<img width="236" height="314" alt="image" src="https://github.com/user-attachments/assets/40d90b02-4425-4acd-a99c-c3cc1c8aba6c" />  

그럼 사이드바로 다시 가서 Stack Management에 들어가보자  

<img width="807" height="679" alt="image" src="https://github.com/user-attachments/assets/cc2438b5-19a6-4d9b-8f19-1082a1e70981" />  

Oops!! 아무 것도 안 보인다, 이 빈 공간을 우리를 무력하게 만들고 있다.  
그러나 걱정마라 사실 여기에는 숨겨진 사이드바가 하나 더 있다  
위의 삼지창 말고 바로 밑에 있는 삼지창을 눌러보자  

<img width="232" height="605" alt="image" src="https://github.com/user-attachments/assets/5bb5841b-ea1f-4321-b57e-b872dd192072" />  

우리가 다룰 관심 대상은 Data이다  
근데 밑에 있는 Alerts도 눈에 밟힌다.  
알람 설정 같은데 일단 지금은 이게 관심 대상이 아니다.  
어서 Index Management를 누르자  

<img width="904" height="446" alt="image" src="https://github.com/user-attachments/assets/b76b8ea2-af8b-4cb0-aefd-d9a6c0edd0cd" />  

뭔가가 나와있다. 사실은 이 또한 처음에는 안 보인다. 사실 내가 인덱스를 불러온거다.  
(어리석게도 인덱스 이름을 snake_name 형식대로 안 했다. 다음에는 이런 실수를 하지 말자)  
빨리 Create index를 눌러라  

<img width="422" height="267" alt="image" src="https://github.com/user-attachments/assets/041fd07d-2925-4eac-9a5e-2000b11fc51f" />  

여기 Create Index에 불러오고 싶은 index 이름을 작성해주자  
우리는 metric 정보를 가져올 것이므로 index mode를 standard로 해준다.  
또 다른 설정으로는 Lookup이 있는데 이는 정적 데이터에서 주로 쓰이는 것이다.  

<img width="615" height="130" alt="image" src="https://github.com/user-attachments/assets/d8631a60-ecf5-4028-a6d9-d57b723aa190" />  

보면 Health가 yellow로 쩍혀 있는데 이는 단일 노드로 해서 Primaries가 하나만 있으니 이 노드가 망가졌을 때 위험하다는 경고 표시이다. 가용성을 위해 Replica를 두면 Green으로 뜨지만 일단 우리는 개발 중이니 이는 가볍게 무시하자.  

## 📋 데이터를 테이블 형식으로 확인

다시 사이드 바로 들어가서 Discover로 들어가면 아까 보여줬던 화면을 볼 수 있다.  

<img width="943" height="379" alt="image" src="https://github.com/user-attachments/assets/b75b233b-b579-4d51-a4e1-2acb0340ef05" />  
데이터가 보기에는 매우 불편하게 되어있다.  
이를 편하게 보기 위해서는 밑에 있는 사이드바를 눌러줘야한다.  

<img width="292" height="431" alt="image" src="https://github.com/user-attachments/assets/6c221018-61fa-4bb0-9e61-504df88a679e" />  

여기서 사용할 수 있는 필드들을 나타내고 있다.  

<img width="660" height="593" alt="image" src="https://github.com/user-attachments/assets/b12f05fd-ae72-4e47-bf83-c45348c70bce" />  

여기서 해당 필드를 누르면 데이터 정보들을 많이 존재하는 순부터 확인할 수 있다.  

<img width="360" height="288" alt="image" src="https://github.com/user-attachments/assets/a2ff31f5-a039-4f1e-b965-8a17c7502440" />  

범위에 따른 통계도 볼 수 있다.  
이를 거두절미하고 duration 옆에 뜨던 (+) 버튼을 눌러보자

<img width="951" height="681" alt="image" src="https://github.com/user-attachments/assets/1c2b5eb5-567d-4ecc-bbce-f41ef72d3fd6" />  

그러면 뭔가 불편하지만 테이블 형식으로 데이터가 보이는 듯 하다.  
나머지 필드들도 추가해보자  
<img width="953" height="706" alt="image" src="https://github.com/user-attachments/assets/d3a9b4a9-c3eb-467e-b0bc-b9baa98acd97" />  

이제 좀 볼만해진 듯 하다  

<img width="415" height="183" alt="image" src="https://github.com/user-attachments/assets/6f8ac725-e4f5-48f1-b77e-9a03f59c7563" />  

여기서 +를 누르면 해당 값만 보이고 -를 누르면 해당 값은 테이블에서 제외된다.  

만약 필터 조건을 누르면  
<img width="405" height="367" alt="image" src="https://github.com/user-attachments/assets/c9df4c50-d552-4ec4-9d8e-d34351280d38" />  
이렇게 나타나는데 위의 초록색 글씨 옆에 x를 누르면 해당 필터 조건을 해제할 수 있다.  

<img width="245" height="94" alt="image" src="https://github.com/user-attachments/assets/76f47823-fe6b-4d7c-9c53-72eb749d3b98" />  

이걸 누르면 정렬할 값을 선택할 수 있다.  
<img width="210" height="161" alt="image" src="https://github.com/user-attachments/assets/217e38fe-b430-47d5-b51a-61c882e08b6e" />  

보면 숫자 타입 데이터 중에 고를 수 있는 걸 확인할 수 있다.  

<img width="943" height="548" alt="image" src="https://github.com/user-attachments/assets/3d10835b-51c0-430f-af35-dca2eccff36a" />  

<img width="939" height="301" alt="image" src="https://github.com/user-attachments/assets/3efbf22e-4cd8-4781-87dc-3e4159c04dfe" />  

이렇게 검색창을 이용해서 필터 조건을 설정할 수도 있다.  

## 🖼️ Dashboard로 데이터 확인하기

<img width="707" height="498" alt="image" src="https://github.com/user-attachments/assets/68d0b895-f57d-4f13-9466-30f8d14aef8c" />  

대시보드를 누르면 이처럼 화면이 나온다, Creaet a dashboard를 눌러주자  
그럼 

<img width="946" height="814" alt="image" src="https://github.com/user-attachments/assets/28730627-e833-4556-94f6-71a84c505866" />  

이처럼 화면이 나오는데 아까처럼 필드들이 위에서 보인다. 그런데 여기서 밑에를 보면
<img width="965" height="168" alt="image" src="https://github.com/user-attachments/assets/a0808ff0-17d0-4bd7-9563-d6060963387d" />  

이렇게 하단에서 뭔가 선택하는 것이 나타나는데 여기서 대시보드의 수직축과 수평축을 선택할 수 있다.  

수평축과 수직축 설정을 마치면  

<img width="817" height="386" alt="image" src="https://github.com/user-attachments/assets/cfdcdb92-94d2-4dce-9a1f-c4b12b0668e4" />  

이와 같은 그래프를 확인할 수 있는데  
해당 그래프에 대한 이야기는 `학습 & 구현 경험`에서 다루도록 하겠다.  





