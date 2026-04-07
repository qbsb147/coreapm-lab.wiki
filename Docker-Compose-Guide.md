# Docker Compose 총정리

## 1. Docker Compose란?

Docker Compose는 여러 컨테이너를 하나의 YAML 파일(`docker-compose.yml`)로 정의하고 실행할 수 있는 도구입니다. 서비스 단위로 관리 가능하여 개별 컨테이너를 Docker CLI로 일일이 관리할 필요가 없습니다.

* 주요 명령어:

```bash
docker compose up        # 모든 서비스 컨테이너 실행
# 정의된 services 항목의 컨테이너를 빌드 및 시작

docker compose down      # 모든 서비스 종료, 네트워크 및 볼륨 제거
# 컨테이너 중지 후 생성된 네트워크와 볼륨까지 정리

docker compose logs      # 서비스 컨테이너 로그 확인
# 각 컨테이너의 표준 출력 로그를 확인

docker compose ps        # 실행 중인 컨테이너 상태 확인
# 컨테이너 ID, 상태, 포트 매핑 정보 확인
```

## 2. 기본 파일 구조

Compose 프로젝트의 기본 구조:

```
project/
├─ docker-compose.yml   # Compose 설정 파일, 서비스 정의 및 옵션 포함
├─ Dockerfile           # 앱 빌드용 Dockerfile
├─ app/
│  └─ main.py           # 애플리케이션 소스 코드
└─ db/
   └─ init.sql          # DB 초기화 스크립트
```

설명: YAML 파일과 Dockerfile을 함께 사용해 서비스 구성과 앱 이미지를 관리할 수 있음.

## 3. YAML 기본 구조

```yaml
version: "3.9"  # Compose 파일 버전, 최신 권장
services:        # 컨테이너 단위 정의
  web:           # 서비스 이름
    image: nginx:latest  # 사용할 이미지
    ports:
      - "8080:80"  # 호스트:컨테이너 포트 매핑
    volumes:
      - ./html:/usr/share/nginx/html  # 로컬 폴더를 컨테이너 내부에 마운트
    environment:
      - NGINX_HOST=localhost         # 컨테이너 환경변수 설정
      - NGINX_PORT=80
    networks:
      - frontend                     # 서비스가 속할 네트워크

networks:
  frontend:
    driver: bridge  # 브리지 네트워크로 서비스 연결

volumes:
  db_data:  # 데이터 지속성을 위한 볼륨 정의
```

설명: services에서 각 컨테이너 정의, ports와 volumes로 외부와 연계, networks로 내부 통신 관리.

## 4. 주요 키워드 및 예제

### (1) services

```yaml
services:
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: testdb
    ports:
      - "3306:3306"
    volumes:
      - db_data:/var/lib/mysql
```

설명: 서비스 단위로 컨테이너 정의. DB 컨테이너를 예로 들어 환경변수, 포트, 볼륨 설정 포함.

### (2) build

```yaml
web:
  build:
    context: ./app        # Dockerfile 경로 지정
    dockerfile: Dockerfile
  ports:
    - "5000:5000"
```

설명: Dockerfile을 기반으로 이미지를 빌드. context는 빌드 컨텍스트, dockerfile은 명시적 경로.

### (3) ports

```yaml
ports:
  - "호스트포트:컨테이너포트"
```

설명: 호스트에서 컨테이너로 트래픽 전달 포트 매핑.

### (4) volumes

```yaml
volumes:
  - ./data:/var/lib/mysql
```

설명: 컨테이너 데이터 지속성 확보. 로컬 디렉토리와 컨테이너 디렉토리를 연결.

### (5) networks

```yaml
networks:
  backend:
    driver: bridge
```

설명: 서비스 간 통신을 위한 네트워크 정의. 브리지 타입 사용 시 동일 네트워크 내 컨테이너 간 통신 가능.

### (6) environment

```yaml
environment:
  SPRING_PROFILES_ACTIVE: dev
  DB_HOST: db
```

설명: 컨테이너 내 환경변수 설정. 애플리케이션 구성 또는 DB 연결 정보 전달 용도.

### (7) depends_on

```yaml
web:
  depends_on:
    - db
```

설명: 컨테이너 시작 순서 지정. db 컨테이너가 먼저 시작되도록 보장. 단 서비스 준비 완료까지는 확인하지 않음.

### (8) healthcheck

```yaml
healthcheck:
  test: ["CMD", "curl", "-f", "http://localhost:8080"]
  interval: 30s
  retries: 3
```

설명: 컨테이너 상태 확인. 실패 시 재시작 정책과 연계 가능.

### (9) restart

```yaml
restart: unless-stopped
```

설명: 컨테이너 종료 시 자동 재시작 정책 설정. unless-stopped는 명시적 중단 전까지 계속 재시작.

## 5. Compose 파일 버전

* 3.x: Swarm 모드 지원, 최신 권장
* 2.x: 이전 Docker 버전 호환, 일부 기능 제한
* 권장: `version: "3.9"`
  설명: 최신 Docker 환경과 호환, Swarm 모드에서 클러스터 서비스 관리 가능.

## 6. 백엔드 + DB + Redis 예제

```yaml
version: "3.9"

services:
  app:
    build: ./app
    ports:
      - "8080:8080"
    environment:
      SPRING_PROFILES_ACTIVE: dev
      DB_HOST: db
      REDIS_HOST: redis
    depends_on:
      - db
      - redis

  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: root
      MYSQL_DATABASE: mydb
    volumes:
      - db_data:/var/lib/mysql

  redis:
    image: redis:7.0
    ports:
      - "6379:6379"

volumes:
  db_data:
```

설명: 백엔드 애플리케이션, MySQL DB, Redis 캐시 서버 구성. depends_on으로 순서 보장, volumes로 데이터 유지.

## 7. 모범 사례

1. 환경 분리: `.env` 파일 사용

```yaml
env_file:
  - .env
```

설명: 환경별 설정을 파일로 관리, 코드와 설정 분리.
2. 볼륨 사용: 데이터 지속성 확보
3. 네트워크 정의: 외부 접근 제한
4. Healthcheck + depends_on: 서비스 안정성 확보
5. 서비스 이름 일관성: 컨테이너 간 참조 용이

## 8. 자주 쓰는 명령어

```bash
docker compose up -d              # 백그라운드 실행, 터미널 잠금 없이 서비스 시작
docker compose down -v            # 컨테이너, 네트워크, 볼륨 모두 제거
docker compose logs -f            # 실시간 로그 확인, -f 옵션으로 지속 확인
docker compose ps                 # 컨테이너 상태 및 포트 확인
docker compose exec app sh        # 컨테이너 내부 쉘 접속
docker compose build --no-cache   # 캐시 없이 이미지 재빌드
```

설명: Compose 사용 시 필수 명령어, 서비스 실행과 관리, 디버깅 용도.
