# 🚀 APM Agent 구성 가이드 (최종 정리 / 실전 기준)

## 📌 개요

Elastic APM을 이용해 애플리케이션 성능을 수집하는 전체 흐름

```text
Application (APM Agent) → APM Server → Elasticsearch → Kibana
```

## ⚙️ 필수 구성 요소 (최소 실행 기준)

👉 실제로 “APM이 동작하는 데 필요한 것만” 추린 구성

### 🧩 Elasticsearch

```yaml
elasticsearch:
  image: docker.elastic.co/elasticsearch/elasticsearch:${ELASTIC_VERSION}
  container_name: elasticsearch
  environment:
    - discovery.type=single-node
    - xpack.security.enabled=false
  ports:
    - "9200:9200"
  volumes:
    - es_data:/usr/share/elasticsearch/data
  networks:
    - apm-network
```

### 🧠 APM Server

```yaml
apm-server:
  image: docker.elastic.co/apm/apm-server:${ELASTIC_VERSION}
  container_name: apm-server
  ports:
    - "8200:8200"
  environment:
    - output.elasticsearch.hosts=["http://elasticsearch:9200"]
    - apm-server.host=0.0.0.0:8200
  depends_on:
    - elasticsearch
  networks:
    - apm-network
```

### 📊 Kibana (결과 확인용)

```yaml
kibana:
  image: docker.elastic.co/kibana/kibana:${ELASTIC_VERSION}
  container_name: kibana
  ports:
    - "5601:5601"
  environment:
    - ELASTICSEARCH_HOSTS=http://elasticsearch:9200
  networks:
    - apm-network
```

## 📦 APM Agent 설정

### 🛠 Gradle 의존성

```gradle
implementation "co.elastic.apm:apm-agent-api:$elasticApmVersion"
```

👉 핵심 포인트

* `elastic-apm-agent` dependency는 필수 아님
* 실제 동작은 **javaagent가 담당 (확실함)**

## ⚡ Agent 적용 (핵심)

### 🧷 bootRun 설정

```gradle
bootRun {
    jvmArgs = ["-javaagent:./apm/elastic-apm-agent-${elasticApmVersion}.jar"]
}
```

👉 의미

* 애플리케이션 시작 시 Agent 주입
* Bytecode Instrumentation 수행

### 🧠 JVM 옵션

```bash
-Delastic.apm.service_name=coreapm
-Delastic.apm.application_packages=io.github.chance.coreapm
-Delastic.apm.server_urls=http://127.0.0.1:8200
```

## 🔍 동작 확인

### ✅ 체크 흐름

👉 순서대로 확인

* APM Server 실행 (`:8200`)
* 애플리케이션 실행 (Agent 포함)
* Kibana 접속 (`http://localhost:5601`)
* APM 메뉴 → `coreapm` 서비스 확인

### 📈 정상 동작 기준

✔ 트랜잭션 생성됨
✔ API 호출 시 span 생성됨
✔ 응답시간 / 에러율 표시됨

## 🚨 필수 체크 포인트

### ❗ 1. Agent 파일 경로

```bash
-javaagent:./apm/elastic-apm-agent-${elasticApmVersion}.jar
```

👉 실제 파일 존재해야 함
👉 경로 틀리면 **APM 자체가 동작 안함 (확실함)**

### ❗ 2. application_packages

```bash
io.github.chance.coreapm
```

👉 이 패키지 기준으로 트레이싱 수행
👉 잘못 지정하면 데이터 안 찍힘

### ❗ 3. server_urls

```bash
http://127.0.0.1:8200
```

👉 Docker 환경에서는 상황에 따라 변경 필요 (확실하지 않음)

* 로컬 실행 → `localhost`
* 컨테이너 내부 → `apm-server`

## 🧾 최종 정리

👉 최소 구성

* Elasticsearch
* APM Server
* Kibana
* Java Agent

👉 실행 순서

1. Docker 실행 (ES + APM + Kibana)
2. Spring Boot 실행 (javaagent 포함)
3. Kibana에서 APM 확인

## 🔥 핵심 결론

👉 APM에서 가장 중요한 건 단 하나

✔ **javaagent 적용 여부**

* dependency ❌ (보조)
* javaagent ✅ (핵심)

## 📌 참고

* Elastic APM 공식 문서 (버전별 설정 상이 → 최신 문서 확인 필요)
