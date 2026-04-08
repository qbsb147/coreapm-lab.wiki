# Elasticsearch 용어 정리

> Elasticsearch를 이해하기 위해서는 우리에게 이미 익숙한 MySql 용어로 비교하는 것이 이해하기에 용이하다.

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

## 🖥️ Node
- Elasticsearch: 하나의 서버 인스턴스
- MySQL: DB 서버 하나

📝 예시
```bash
GET /_cat/nodes?v
```

---

## 🌐 Cluster
- Elasticsearch: 여러 Node의 집합
- MySQL: Replication Cluster 또는 DB Cluster

📝 예시
```bash
GET /_cluster/health
```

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
