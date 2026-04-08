우리가 직접 엘라스틱서치 9200 포트에서 요청을 보내고 응답을 받을 수는 있지만   
CLI가 아닌 GUI를 사용하기 위해서는 kibana를 활용해야한다.  

따라서 우리는 kibana에 요청을 보내고 kibana가 엘라스틱서치에 요청을 보내고 받는 형식으로 컴포즈를 구성해줘야한다.  

## 🐳 Docker-compose.yml 전체

```yml
version: "3.9"

services:
  elasticsearch:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: elasticsearch
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
#      - xpack.security.http.ssl.enabled=false
    ports:
      - "9200:9200"
#      - "127.0.0.1:9300:9300"
    volumes:
      - es_data:/usr/share/elasticsearch/data
  kibana:
    image: docker.elastic.co/kibana/kibana:9.3.2
    container_name: kibana
    ports:
      - 127.0.0.1:5601:5601
    environment:
      - ELASTICSEARCH_HOST=http://elastic:9200
volumes:
  es_data:

networks:
  elastic-network:
    driver: bridge
```
여기서 우리는 service만 살펴볼 것이다.  
일단 kibana 부터 살펴보자  

## 🖥️ Kibana 서비스

```yml
  kibana:
    image: docker.elastic.co/kibana/kibana:9.3.2
    container_name: kibana
    ports:
      - 127.0.0.1:5601:5601
    environment:
      - ELASTICSEARCH_HOSTS=http://elastic:9200
```
kibana의 컨테이너 이름을 지어주고 있고 공식 image를 받아오고 있다 여기서 사용하는 port는 5601 포트이다.  
여기서 environment는 컨테이너 실행 시 환경 변수 주입하는 것이다.  
ELASTICSEARCH_HOSTS는 변수 이름이며 9200 포트를 할당하고 있다. 이는 kibana가 요청을 보낼 주소를 알려주는 역할을 한다.  


## 🔍 Elasticsearch 서비스

```yml
  elasticsearch:
    build:
      context: .
      dockerfile: Dockerfile
    container_name: elasticsearch
    environment:
      - discovery.type=single-node
      - xpack.security.enabled=false
#      - xpack.security.http.ssl.enabled=false
    ports:
      - "9200:9200"
#      - "127.0.0.1:9300:9300"
    volumes:
      - es_data:/usr/share/elasticsearch/data
```
이제 elasticsearch를 살펴보자 이도 image를 사용해도 되지만 필요에 따라 Dockerfile를 build하고 있다.  
이에 대한 설명은 나중에 해주도록 하겠다.  
`discovery.type`를 통해 단일 노드에서 실행하도록 하고 있고 xpack.security.enabled=false를 통해 보안 기능 전체를 비활성화 해주고 있다 이걸 끄면 인증, 권한 관리, HTTPS, 토큰/JWT 설정하는 것을 끔으로써 개발하기에 용이한 환경을 만들어준다.  
`- xpack.security.http.ssl.enabled=false` 를 사용하면 HTTPS를 비활성화하는데 강의에는 나와있어서 적었지만 사실상 위의 설정 때문에 불필요하고 실제로도 잘 돼서 주석 처리를 해놨다.  
일단 엘라스틱서치는 우리가 직접 CLI로 조작하지 않고 kibana를 통해 요청을 받을 것이기 때문에 `127.0.0.1`를 설정해주지 않았다.  
volumes를 통해 데이터를 컨테이너 밖(볼륨)에 저장하도록 해주면 설정이 마무리 된다.  

```yml
    build:
      context: .
      dockerfile: Dockerfile
```
마지막으로 이에 대해 설명하겠다.  
context에서 . 는 현재 project 폴더 전체를 가르키며  
Dockerfile이나 소스 코드, 설정 파일 같은 것들ㅇ르 context 안에서만 접근 가능하다.  

## 📝 Dockerfile

그럼 이제 Dockerfile를 살펴보겠다.  
```bash
FROM docker.elastic.co/elasticsearch/elasticsearch:9.3.2

# Nori Anallyzer 플러그인 설치
RUN bin/elasticsearch-plugin install analysis-nori
```
보면 여기서 FROM으로부터 이미지를 받고 있는 것을 확인할 수 있다.  
여기서 RUN은 이미지 빌드 중 실행하는 것을 뜻한다.  
즉, 실행 결과가 이미지에 반영되게 된다.  
참고로 여기서 install 하고 있는 것은 한글 버전 analysis를 설치하는 것이다.  