# 🐳 Docker Overview 🧠

## ▶️ [YouTube 참고 영상](https://www.youtube.com/watch?v=IqnAiM1A0d8&list=PLlTylS8uB2fDLJRJCXqUowsOViG-ZKnWy&index=17)

## 🐳 Docker란?
- **컨테이너 단위로 애플리케이션 패키징 및 실행 플랫폼**
- 실행 환경(OS, 라이브러리 등)을 함께 포함 → 환경 차이 문제 해결
- 장점:
  - 환경 설정 불일치 최소화
  - 배포 및 확장 용이
  - 격리된 실행 환경 제공

---

## 📦 Container vs Image

**Image 🖼**
- 컨테이너 실행을 위한 **불변(Immutable) 템플릿**
- 애플리케이션 + 실행 환경 포함
- 변경 불가, 여러 컨테이너 생성 가능

**Container 🏃**
- Image를 기반으로 **실행되는 독립 프로세스**
- 생성, 실행, 종료 가능
- 상태 유지 가능(Volume 연결 시)

---

## ⚙️ Docker 주요 개념

**Docker Engine 🛠**
- 컨테이너를 생성하고 실행하는 핵심 런타임
- 이미지 → 컨테이너 변환 과정 관리

**Dockerfile 📄**
- 이미지를 생성하기 위한 설정 파일
- 애플리케이션 빌드 과정 정의
- 주요 지시어:
  - `FROM`, `RUN`, `COPY`, `CMD`, `EXPOSE` 등

**Docker Compose 🧩**
- 여러 컨테이너를 하나의 서비스처럼 관리
- YAML 기반 설정
- 명령어 예시:
  - `docker-compose up -d`
  - `docker-compose down`

---

## 🌐 Docker Network Guide

> Docker 컨테이너 네트워크 구조 및 주요 타입 상세 정리

### 🌉 1. Bridge Network
- **설명**: Docker 기본 네트워크, 격리된 환경 제공
- **특징**
  - 컨테이너 간 DNS 이름으로 통신 가능
  - 외부 접근 시 포트 포워딩(-p) 필요
- **장점**: 격리된 환경, 안전성 높음
- **단점**: 외부 접근 시 포트 매핑 필요
- **사용 예시**
docker network create mybridge
docker run -d --name web --network mybridge nginx
docker run -d --name db --network mybridge mysql

### 🏠 2. Host Network
- **설명**: 컨테이너가 호스트 네트워크를 그대로 사용
- **특징**
  - 컨테이너가 호스트 IP와 포트를 공유
  - 포트 포워딩 필요 없음
- **장점**: 네트워크 성능 빠름, 외부 접근 단순
- **단점**: 포트 충돌 가능, 보안 격리 감소
- **사용 예시**
docker run -d --network host nginx

### 🔗 3. Container Network
- **설명**: 한 컨테이너가 다른 컨테이너의 네트워크 네임스페이스 공유
- **특징**
  - `--network container:<name>` 옵션 사용
  - 동일 IP, 동일 네트워크 스택 공유
- **장점**: 내부 통신 최적화
- **단점**: 격리 없음, 연결된 컨테이너 영향 가능
- **사용 예시**
docker run -d --name app nginx
docker run -d --network container:app busybox

### 🔹 DNS 기반 컨테이너 이름 통신
- Docker 네트워크 내에서 컨테이너 이름을 DNS처럼 사용 가능
- Compose 사용 시 서비스 이름이 DNS 역할 수행
services:
  web:
    image: nginx
  db:
    image: mysql
- 예시: `web` 컨테이너에서 `db` 컨테이너 접근
ping db

---

## 💾 Volume
- 컨테이너는 기본적으로 휘발성 저장소
- 데이터를 유지하기 위해 Volume 사용

**특징**
- 컨테이너 삭제 후에도 데이터 유지
- 호스트와 데이터 공유 가능
- 마운트 방식:
  - `docker run -v <volume_name>:<container_path> <image>`
