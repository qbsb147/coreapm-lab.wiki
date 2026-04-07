## 🚀 Docker 소개

Docker는 애플리케이션과 환경을 어디서나 동일하게, 가볍고 빠르게 실행 · 배포를 하기 위해 사용한다.  
그렇기 때문에 서버 구축 · 운영에서 쓰기에 용이하다.  

출처: [[10분 테코톡] 새양의 가상화와 도커](https://www.youtube.com/watch?v=bEbW6zA0krY)
<img width="853" height="356" alt="image" src="https://github.com/user-attachments/assets/9bd3e8b3-d917-4327-8fc0-c5be3a454e2d" />

그 이유는 VM이 전체 OS 단위로 격리되는 반면, 도커는 애플리케이션과 라이브러리 단위로 격리되기 때문이다.  
VM은 CPU, 메모리, 저장장치를 논리적으로 분리해 사용하므로 무겁다. (건물로 비유하면 한 프로그램이 한 층 전체를 차지하는 셈이다.)  

반면 도커는 애플리케이션을 이미지 단위로 패키징하고, 도커 데몬(daimōn: 보이지 않는 영혼, 백그라운드에서 서비스를 처리하는 프로그램)에 의해 컨테이너 단위로 실행된다. (건물로 비유하면, 컨테이너는 컨테이너 자체를 옮기면서 어디서든 쓸 수 있듯이 이미지를 기반으로 어디서든 다시 열 수 있다.)   
그래서 도커는 가볍고, 리소스 효율이 높아 빠르게 실행할 수 있다.  

일단 기존에는 TPM 2.0 하드웨어 기반 보안 칩이 컴퓨터에 없어서 Docker를 활용하기에는 제약이 있었지만 지금은 컴퓨터를 새로 맞췄으니 Docker를 활용해서 여러 플랫폼을 컨테이너에서 실행하는 식으로 개발 환경을 구축해볼려한다.

만약 프로젝트를 Docker에 띄우고 싶다면 Dockerfile를 작성하면 되지만 지금은 불필요하니 이는 건너뛴다.

그럼 우리는 prometheus와 grafana의 이미지를 가져오고 각각 컨테이너에 담아보자.

## 🐳 Docker 이미지 다운로드

```bash
docker pull prom/prometheus:latest
docker pull grafana/grafana:latest
```
cmd를 실행하고 이런 식으로 이미지를 받을 수도 있지만  
<img width="508" height="418" alt="image" src="https://github.com/user-attachments/assets/b742e0ae-1c0f-4313-b809-8776fc2849b0" />  

이런 식으로 Docker Hub에서 검색해서 이미지를 받을 수도 있다.
어쨋든 2개의 이미지를 받도록 한다.  
<img width="849" height="145" alt="image" src="https://github.com/user-attachments/assets/a33cd629-1f01-4f84-ac37-12cf34db1265" />  
그럼 이렇게 2개의 이미지를 확인할 수 있다. (벌써 이걸 받은 게 13일 전이라니...)   

`PS C:> docker run -d -p 8080:8080 --name prome prom/prometheus`  
`docker run -d -p <host>:<container> --name <name> <image>`  
이렇게 run를 실행하면 해당 컨테이너를 실행할 수 있지만 사실 compose를 사용한다면 이는 불필요하다

## 📝 Docker Compose 설정

우리는 Compose를 사용해 이들을 하나의 서비스에 담아서 한 번에 실행시킬 수 있도록 만들자  

먼저 프로젝트의 루트 경로에 `docker-compose.yml` 파일을 만들어주고 해당 내용을 작성해준다.
먼저 Compose 파일 포맷 버전을 입력해주고
```yml
version: "3.9"
```

```yml
networks:
  apm-network:
    driver: bridge
```
이렇게 이들이 하나의 네트워크를 사용해서 서로가 소통되도록 만들어줘야한다.  
이를 위해 기본값인 bridge를 사용하도록 한다.    
여기서 `apm-network`는 우리가 사용할 네트워크 명을 사용자 정의한 것이다.  

bridge말고도 네트워크 종류로서는 host, overlay가 있는데 bridge는 NAT(네트워크 주소 변환)를 사용해 컨테이너끼리 이름 기반 통신이 가능하도록 한다. 즉, 호스트가 컨테이너에 접근하려면 포트 포워딩 같은 방식으로 NAT을 통해 접근해야한다.  

아무래도 이것이 기본값인 이유는 어느 정도 격리된 서브넷 안에서 실행되다보니 포트를 호스트의 로컬 인터페이스에만 바인딩해서 외부 인터넷에서는 접근 불가하게 하고 로컬에서만 접속 가능하게 하는 등 기본적인 보안 정책을 설정해주기 용이하기 때문에 bridge를 기본적으로 사용하는 것이다.

한편 host는 컨테이너가 네트워크를 그대로 사용하는 것이라 취약하고 Overlay는 반대로 호스트에서 컨테이너로 직접 접근이 불가해 격리 수준이 높은 것으로 알면 된다.

하여튼 사설이 길어졌는데 이어서 설명하자면 네트워크를 설정했으니

2개의 이미지를 하나의 서비스에서 컨테이너로 실행되도록 해야한다. 실행은 이미지가 실행되는 것이 아닌 컨테이너가 실행되는 것임을 유의하자.

```yml
services:
  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    ports:
      - "127.0.0.1:9090:9090"
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    networks:
      - apm-network

  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    ports:
      - "127.0.0.1:3000:3000"
    networks:
      - apm-network
    depends_on:
      - prometheus
```

보면 각각 이미지를 가져와서 각자의 컨테이너 이름을 설정해주고 포트 포워딩을 해줘서 각 port를 할당해주고 있다.  
이들이 공유하는 네트워크는 우리가 앞서 설정한 apm-network이다
그리고 grafana 부분을 확인하면 depends_on를 통해 prometheus가 실행하고 나서 grafana가 실행되도록 순서를 보장하고 있다.  

그리고 좀 더 보안을 신경 써주기 위해서 그냥 3000:3000와 같이 설정할 수 있지만 `127.0.0.1:`를 앞에 붙여서 로컬에서만 이를 접근할 수 있도록 해주었다.  

그리고 prometheus를 보면 volumes 하고서는 어떤 파일을 지칭하고 있는데  
우선 volumes의 의미부터 살펴보자면 용량이라는 의미를 갖고 있고 즉 이는, 어떤 공간을 갖고 있다는 의미를 품고 있다.  
`./prometheus.yml` 파일은 해당 이미지 컨테이너가 사라져도 지워지지 않고 남아있는데 따라서 계속해서 어떤 공간을 차지하는 것과 의미가 일맥상통하게 되는 것이다.  
`./prometheus.yml:/etc/prometheus/prometheus.yml` 자체의 의미는 호스트(내 PC)의 파일을 컨테이너 내부 경로 `/etc/prometheus/prometheus.yml`안 위치에 마운트해서 사용한다는 걸 의미한다.  
이제 볼륨의 주인인 prometheus.yml의 내용을 살펴보자, 이는 prometheus의 설정 내용이 담겨있다.  

### 📄 prometheus.yml 설정

```yml
global:
  scrape_interval: 5s

scrape_configs:
  - job_name: 'coreapm'
    metrics_path: '/actuator/prometheus'
    static_configs:
      - targets: ['host.docker.internal:8080']
```
설명 내용에서 `scrape_interval: 5s`를 통해 모든 대상을 5초마다 스크래핑을 하도록 하고 있다. 즉, Prometheus가 매트릭을 수집하는 주기이다.   
```yml
scrape_configs:
  - job_name: 'coreapm'
```이건 Prometheus가 수집할 대상 그룹을 정의한 것이다.  

```yml
metrics_path: '/actuator/prometheus'
```
이는 매트릭을 가져올 HTTP 경로, 스프링 부트 애플리케이션 기준으로 `/actuator/prometheus` 경로에서 매트릭 데이터를 가져오는 것이다.
```yml
static_configs:
  - targets: ['host.docker.internal:8080']
```
이는 실제 수집 대상 호스트와 포트이다.  
host.docker.internal는 Docker 컨테이너에서 호스트 PC를 가리키는 것이다.
보통 컨테이너에서 호스트PC를 가리킬 때는 `host.docker.internal`를 주로 사용하지만, 이를 스프링 컨테이너의 이름으로 값을 대체할 수도 있다.  

## ▶️ Docker Desktop / IntelliJ 실행

이렇게 다 완성됐으면  
<img width="550" height="526" alt="image" src="https://github.com/user-attachments/assets/4b769d9f-89dd-4a58-83b3-8a885fe8a7ba" />  
services 옆에 있는 실행 버튼을 눌러서 해당 서비스를 실행시킬 수 있다 그러면  
<img width="931" height="167" alt="image" src="https://github.com/user-attachments/assets/06009e10-a450-4420-8252-bbc978575c26" />  
이렇게 서비스가 생겨 2개의 컨테이너를 실행한다.  

근데 사실 이렇게 불편하게 DockerDesktop 창과 인텔리제이 창을 왔다갔다하면서 실행시키고 끄고를 해서 불편하게 작업할 필요가 없다.  

<img width="902" height="335" alt="image" src="https://github.com/user-attachments/assets/780444fb-454d-4fa2-8d27-bb0aaa2c7329" />  

이렇게 인텔리제이 서비스 자체를 활용해서 도커 서비스를 실행할 수 있기 때문이다.  
<img width="239" height="408" alt="image" src="https://github.com/user-attachments/assets/5ceb4e00-6fc4-4e00-aab6-65442e5176f0" />   
이를 통해 우리가 설정했던 내용들을 확인할 수 있다.  

이제 도커를 통해 우리는 불편하게 로컬에서 prometheus를 실행해줄 필요도 없이 간단하게 2개의 플랫폼을 실행시키는 환경을 구축해주었다.  

이제 인텔리제이 하나로 프로젝트를 진행하면서 각 플랫폼을 같이 실행시켜주며 작업을 해보자
