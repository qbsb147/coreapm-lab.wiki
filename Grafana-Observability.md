# 📈 그라파나 프로메테우스 연동 후 관측
## 개요
지난번 Prometheus와 연동해서 성능을 관측하는 걸 구현했었다.  
이제는 이를 Grafana를 사용하여 시각화해본다.  

## ✨ 시각화  
우선 [Grafana 설치 및 구성](https://github.com/qbsb147/coreapm-lab/wiki/Grafana-install)를 따라 설치 및 실행을 해본다.   
  
[Prometheus 설치 및 구성](https://github.com/qbsb147/coreapm-lab/wiki/Prometheus-install)에 따라 설치 된 프로메테우스 설치 폴더에 가서 prometheus.exe를 실행시켜주고 

<img width="304" height="365" alt="image" src="https://github.com/user-attachments/assets/1da4e5c9-ffc9-4c37-a566-be30c03384f7" />
화면이 뜨면 실행 준비 완료다

그리고  
<img width="535" height="134" alt="image" src="https://github.com/user-attachments/assets/78e44673-6afa-4205-a86a-80c7280caf2c" />  
에 입력해준 api.current.requests를  
<img width="669" height="169" alt="image" src="https://github.com/user-attachments/assets/3d317b52-2437-4ded-b3eb-2b5d67edb18f" />  
여기에 입력해주고 Refresh를 눌러주자  
<img width="668" height="413" alt="image" src="https://github.com/user-attachments/assets/828a9030-b862-4ba3-a23a-aa1d34724320" />  
이러면 판넬이 뜬 걸 확인할 수 있다.  
여기서 http://localhost:8080/async를 여러 번 요청해보자   
<img width="678" height="424" alt="image" src="https://github.com/user-attachments/assets/6f4a1baa-92e2-4d87-bca4-52d0cfbb6bd7" />  
그래프가 안 뜬다. 이는 실행 주기가 길어서 확인이 안 되는 것이다.  
최신화시키는 주기를 줄여서(Query options에서 Interval의 주기를 15s로 맞췄다.) 실시간으로 확인하는 느낌이 나도록 하고 새로고침을 해보자.  
<img width="428" height="311" alt="image" src="https://github.com/user-attachments/assets/7f60d511-ae2c-4379-8b58-cf27535a87a7" />  
그래프가 잘 실행되는 것을 확인할 수 있다.   
값을 여러 번 보냈음에도 최대 높이가 5인 이유는  
1. 우선 우리는 thread의 생성값을 5로 맞췄었다.  
2. 그리고 해당 쿼리를 실행시켰을 때 5초 동안 대기를 한다.
따라서 하나의 요청마다 5초 동안 하나의 스레드를 점유하고 있기 때문에 더 이상 비동기로 요청을 받을 수 있는 스레드가 없어서 최댓값이 5로 나오는 것이다.  

## 🔔 디스코드로 알람 울리기  

### 보내는 값 설정
어느 임계값을 넘었을 때 경고 신호를 알리기 위해 알람을 보내도록 할 수 있다.  
그럼 우선 임계값을 설정해보자  
마침  
<img width="246" height="263" alt="image" src="https://github.com/user-attachments/assets/7611c958-497c-4026-9307-4096b008fda3" />  
여기 스레쉬홀드가 보인다.  
여기서 일단 스레드가 5개이기 때문에 임계값을 4로 설정한다. 그리고 Show threshholds를 off에서 As lines로 맞추면  

<img width="661" height="386" alt="image" src="https://github.com/user-attachments/assets/c82e663e-8d7b-43ee-9c57-7a5d093c821f" />  

그래프에서 임계값 선이 나타난 것을 확인할 수 있다.  
근데 여기서 문제는 감지하는 것이 Range Type 자체를 보고 알람을 보내지 않는다는 것이다.  
Range는 시점 구간을 보여주는 것이므로 Type를 Instant로 바꾸거나 Both로 바꾼다.  
혹은 최근 몇 초간의 평균 시간 혹은 최대값처럼 쿼리를 바꿔서 단일값이 나타내서 이를 알림을 보내도록 해줘야한다.  
근데 우리는 그래프를 확인하면서 현재 시점의 알람을 받아보고 싶기 때문에 Both를 실행한다.  
그리고 Exemplars를 활성화시키면  
<img width="667" height="128" alt="image" src="https://github.com/user-attachments/assets/0757a2f8-3082-41d1-9d9d-9233f5b4d00a" />  
현재 시점의 노란점을 확인할 수 있다.  

## 알람 설정
전체 목록에서 Alerting를 선택해준다.  
<img width="925" height="827" alt="image" src="https://github.com/user-attachments/assets/850c353f-bbc2-4a3e-bba0-da891153a621" />  
여기서 Manage alert rules에 들어간다.  
New alert rule를 눌러 새로 추가해보자.  

이름은 간단하게 Alert로 하고  
쿼리문에 데이터 조회 쿼리를 입력하기 위해 api_current_requests를 입력하도록 한다.  
그리고 옵션에서 instant를 선택하면   
<img width="546" height="265" alt="image" src="https://github.com/user-attachments/assets/00b77019-5177-4d91-bad2-9562ff524900" />  
가 뜨는데 여기서 우리는 A의 값이 4가 넘으면 알람이 울리도록 하자

적절히 입력해주고 특히 즉시값을 우린 확인할 것이기 때문에 Pending period를 0s로 입력한다.  
<img width="529" height="185" alt="image" src="https://github.com/user-attachments/assets/c12a0c17-cd76-461e-8a38-1e93f03090f8" />  
여기서 우리가 알람을 보낼 곳을 정한다. 필자는 Discord가 알람 확인하기 편하므로 Discord로 한다.  
새로 생성하기 누르고 Discord를 선택한다.  
<img width="522" height="409" alt="image" src="https://github.com/user-attachments/assets/37e8475d-dc4f-4306-ad75-ced968a68067" />  
이름은 알아서 입력하고 여기서 webhook가 중요한데  
디스코드에 새로운 서버를 하나 만들거나 기존에 이용하고 싶은 서버에서 서버 설정에 들어가야한다.  
여기서 앱의 연동으로 들어가면 웹후크를 찾을 수 있는데 거기서 새로운 웹후크를 만들고 위 주소에 입력해줘야한다.  

이제 설정을 해놨으니 요청을 5번 보내보자  
<img width="327" height="714" alt="image" src="https://github.com/user-attachments/assets/42960da9-6c64-4825-b50a-56e58fb54adf" />  
이렇게 디스코드에 알람이 뜨는 것을 확인할 수 있다.