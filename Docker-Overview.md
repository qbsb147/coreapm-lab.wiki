## 🐳 Docker Overview 🧠

### ▶️ [YouTube 참고 영상](https://www.youtube.com/watch?v=IqnAiM1A0d8&list=PLlTylS8uB2fDLJRJCXqUowsOViG-ZKnWy&index=17)

---

### 🐳 1. Docker란?
- **컨테이너 단위로 애플리케이션 패키징 및 실행 플랫폼**
- 실행 환경(OS, 라이브러리 등)을 함께 포함 → 환경 차이 문제 해결
- 장점:
  - 환경 설정 불일치 최소화
  - 배포 및 확장 용이
  - 격리된 실행 환경 제공

---

### 📦 2. Container vs Image

**Image 🖼**
- 컨테이너 실행을 위한 **불변(Immutable) 템플릿**
- 애플리케이션 + 실행 환경 포함
- 변경 불가, 여러 컨테이너 생성 가능

**Container 🏃**
- Image를 기반으로 **실행되는 독립 프로세스**
- 생성, 실행, 종료 가능
- 상태 유지 가능(Volume 연결 시)

---

### ⚙️ 3. Docker 주요 개념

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

### 🌐 4. 네트워크 구조
- 컨테이너는 기본적으로 **격리된 네트워크**에서 동작
- 같은 네트워크에 속한 컨테이너끼리는 **이름 기반 통신** 가능

**주요 네트워크 타입**
- 🌉 Bridge Network – 기본, 격리된 환경 제공
- 🏠 Host Network – 호스트와 동일 네트워크 사용
- 🔗 Container Network – 컨테이너 간 직접 연결
- DNS 기반 컨테이너 이름 통신 지원

---

### 💾 5. Volume
- 컨테이너는 기본적으로 휘발성 저장소
- 데이터를 유지하기 위해 Volume 사용

**특징**
- 컨테이너 삭제 후에도 데이터 유지
- 호스트와 데이터 공유 가능
- 마운트 방식:
  - `docker run -v <volume_name>:<container_path> <image>`
