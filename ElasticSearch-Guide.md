# Elasticsearch 가이드

## ▶️ [YouTube 강의 영상](https://www.youtube.com/watch?v=VXr1MT2Cjmk&list=PLtUgHNmvcs6r7MnYw3EbVF5hdhaCqSTmv&index=1)

> Elasticsearch를 이해하기 위해서는 우리에게 이미 익숙한 MySql 용어로 비교하는 것이 이해하기에 용이하다.  
> 이를 통해 직접 쿼리를 작성하는 기본 능력을 갖춰보자

---

## 📦 Index
- Elasticsearch: 문서들이 저장되는 논리적 공간
- MySQL: Database 또는 Table

👉 특징  
- ES는 스키마 유연 (동적 매핑 가능)  
- MySQL은 명확한 스키마 필요  

📝 예시
```bash
PUT /products
```

---

## 📄 Document
- Elasticsearch: JSON 형태 데이터 단위
- MySQL: Row (행)

👉 특징  
- ES는 비정형 데이터 저장 가능  
- MySQL은 정형 데이터 중심  

📝 예시
```bash
POST /products/_doc
{
  "name": "맥북 에어 M4",
  "price": 1500000
}
```

---

## 🧩 Field
- Elasticsearch: Document 내부 속성 (key-value)
- MySQL: Column (열)

---

## 🗺️ Mapping
- Elasticsearch: 필드 타입 정의 (스키마)
- MySQL: Table Schema

👉 차이  
- ES는 일부 자동 생성 가능  
- MySQL은 사전 정의 필수  

📝 예시
```bash
PUT /products/_mapping
{
  "properties": {
    "name": { "type": "text" },
    "price": { "type": "long" }
  }
}
```

---

## 🧱 Shard
- Elasticsearch: 데이터를 분산 저장하는 단위
- MySQL: 없음 (유사 개념은 샤딩)

👉 특징  
- ES는 자동 분산  
- MySQL은 직접 샤딩 구현 필요  
- shard는 각각 다른 데이터들을 저장, 같은 데이터를 복사하는 건 replica

📝 예시
```bash
PUT /products
{
  "settings": {
    "number_of_shards": 3,
    "number_of_replicas": 1
  }
}
```

---

## 🖥️ Node(서버)
- Elasticsearch: 하나의 서버 인스턴스
- MySQL: DB 서버 하나

📝 예시
```bash
GET /_cat/nodes?v
```

🏃‍♀️ 실행 결과
```bash
ip         heap.percent ram.percent cpu load_1m load_5m load_15m node.role   master name
172.*.*.*           11       64      1    0.70    0.35     0.13      *         *      *
```
- heap.percent : 힙 메모리 사용률
- ram.percent : 램 메모리 사용률
- cpu : cpu 사용률
- load average : 1분 평균, 5분 평균, 15분 평균
- node.role : 역할 코드
- master : 현재 마스터 코드
- name : 노드 이름
---

## 🌐 Cluster
- Elasticsearch: 여러 Node의 집합
- MySQL: Replication Cluster 또는 DB Cluster

📝 예시
```bash
GET /_cluster/health
```

🏃‍♀️ 실행 결과
```bash
{
  "cluster_name": "docker-cluster",
  "status": "yellow",
  "timed_out": false,
  "number_of_nodes": 1,
  "number_of_data_nodes": 1,
  "active_primary_shards": 40,
  "active_shards": 40,
  "relocating_shards": 0,
  "initializing_shards": 0,
  "unassigned_shards": 3,
  "unassigned_primary_shards": 0,
  "delayed_unassigned_shards": 0,
  "number_of_pending_tasks": 0,
  "number_of_in_flight_fetch": 0,
  "task_max_waiting_in_queue_millis": 0,
  "active_shards_percent_as_number": 93.02325581395348
}
```
✅ 한 줄 핵심 해석

👉
단일 노드 환경에서 레플리카 할당이 안 돼서 yellow 상태 (정상적인 상황)

🔍 주요 필드 해석
1️⃣ status
```bash
"status": "yellow"
```

👉 의미

green → 완전 정상
yellow → 일부 shard 할당 안됨
red → 장애

👉 현재 상태
yellow = 레플리카 문제 (데이터는 안전함)

2️⃣ number_of_nodes

```bash
1
```

👉 노드 1개
→ 분산 불가능 구조

3️⃣ active_primary_shards

```bash
40
```

👉 실제 데이터가 들어있는 샤드 (Primary)
→ 정상 동작 중

4️⃣ active_shards
```bash
40
```

👉 현재 활성화된 전체 샤드

👉 중요한 포인트

primary = 40
active = 40

→ 레플리카는 하나도 없음

5️⃣ unassigned_shards
```bash
3
```

👉 할당 못한 샤드

👉 여기서 핵심
→ 레플리카 shard 3개가 못 붙은 상태

6️⃣ unassigned_primary_shards
```bash
0
```

👉 Primary는 다 살아있음
→ 데이터 유실 없음 (중요)

7️⃣ active_shards_percent
```bash
93.02%
```

👉 전체 샤드 중 약 93%만 정상 할당

🎯 왜 yellow냐 (핵심 원인)

👉 구조가 이거라서:

```bash
노드 1개
Primary shard → 존재
Replica shard → 붙을 곳 없음
```

👉 Elasticsearch 규칙:

Replica는 Primary랑 같은 노드에 못 붙음

---

## 🔍 Analyzer
- Elasticsearch: 텍스트를 검색 가능하게 변환
- MySQL: 없음 (FULLTEXT INDEX 일부 유사)

👉 특징  
- 토큰화 + 필터링 수행  
- 검색 품질 핵심 요소  

📝 예시
```bash
POST /_analyze
{
  "analyzer": "standard",
  "text": "맥북 에어 M4"
}
```

---

## 📚 Inverted Index
- Elasticsearch: 단어 기반 검색 구조
- MySQL: B-Tree Index

👉 차이  
- ES: 단어 → 문서  
- MySQL: 값 → 위치  

---

## 🔎 Query
- Elasticsearch: JSON 기반 검색 쿼리
- MySQL: SQL

📝 예시
```bash
GET /products/_search
{
  "query": {
    "match": {
      "name": "맥북"
    }
  }
}
```

---

## 🌍 REST API
- Elasticsearch: HTTP 기반 API
- MySQL: SQL 프로토콜

📝 예시
```bash
GET /products/_search
POST /products/_doc
DELETE /products
```

---

## 🧠 전체 구조 비교

Elasticsearch  
Cluster → Node → Index → Shard → Document → Field  

MySQL  
Cluster → Server → Database → Table → Row → Column  
