# 🐳 Docker Guide 📓

> APM 프로젝트에서 Docker를 활용하는 기본 가이드 및 명령어 정리

---

## ▶️ [YouTube 참고 영상](https://www.youtube.com/watch?v=IqnAiM1A0d8&list=PLlTylS8uB2fDLJRJCXqUowsOViG-ZKnWy&index=17)


## 🖼 이미지 관련 명령어

| 명령어 | 설명 | 예시 |
|--------|------|------|
| `docker build -t <image_name> .` | Dockerfile 기반 이미지 생성 | `docker build -t myapp .` |
| `docker images` | 로컬에 존재하는 이미지 목록 확인 | `docker images` |
| `docker rmi <image_name>` | 이미지 삭제 | `docker rmi myapp` |
| `docker tag <image> <new_tag>` | 이미지 이름/태그 변경 | `docker tag myapp myapp:v1` |
| `docker pull <image>` | 원격 레지스트리에서 이미지 가져오기 | `docker pull nginx` |
| `docker push <image>` | 이미지를 원격 레지스트리에 업로드 | `docker push myrepo/myapp` |

---

## 🏃 컨테이너 관련 명령어

| 명령어 | 설명 | 예시 |
|--------|------|------|
| `docker run -d -p <host>:<container> --name <name> <image>` | 컨테이너 실행 | `docker run -d -p 8080:8080 --name web myapp` |
| `docker ps` | 실행 중인 컨테이너 확인 | `docker ps` |
| `docker ps -a` | 모든 컨테이너 확인 | `docker ps -a` |
| `docker stop <container>` | 실행 중인 컨테이너 종료 | `docker stop web` |
| `docker start <container>` | 종료된 컨테이너 시작 | `docker start web` |
| `docker restart <container>` | 컨테이너 재시작 | `docker restart web` |
| `docker rm <container>` | 컨테이너 삭제 | `docker rm web` |
| `docker exec -it <container> /bin/bash` | 컨테이너 내부 진입 | `docker exec -it web /bin/bash` |
| `docker logs -f <container>` | 컨테이너 로그 실시간 확인 | `docker logs -f web` |
| `docker inspect <container>` | 컨테이너 상세 정보 확인 | `docker inspect web` |

---

## 🌐 네트워크 관련 명령어

| 명령어 | 설명 | 예시 |
|--------|------|------|
| `docker network ls` | 네트워크 목록 확인 | `docker network ls` |
| `docker network inspect <network>` | 네트워크 상세 확인 | `docker network inspect bridge` |
| `docker network create <name>` | 사용자 정의 네트워크 생성 | `docker network create mynet` |
| `docker network rm <name>` | 네트워크 삭제 | `docker network rm mynet` |

---

## 💾 볼륨(Volume) 관련 명령어

| 명령어 | 설명 | 예시 |
|--------|------|------|
| `docker volume ls` | 볼륨 목록 확인 | `docker volume ls` |
| `docker volume create <name>` | 볼륨 생성 | `docker volume create myvol` |
| `docker volume inspect <name>` | 볼륨 상세 확인 | `docker volume inspect myvol` |
| `docker volume rm <name>` | 볼륨 삭제 | `docker volume rm myvol` |
| `docker run -v <volume_name>:<path> <image>` | 컨테이너와 볼륨 연결 | `docker run -v myvol:/data myapp` |

---

## 🧩 Docker Compose 관련 명령어

| 명령어 | 설명 | 예시 |
|--------|------|------|
| `docker-compose up -d` | Compose 파일 기반 서비스 실행 | `docker-compose up -d` |
| `docker-compose down` | 실행 중인 서비스 종료 | `docker-compose down` |
| `docker-compose ps` | Compose로 실행된 컨테이너 확인 | `docker-compose ps` |
| `docker-compose logs -f <service>` | 특정 서비스 로그 실시간 확인 | `docker-compose logs -f web` |
| `docker-compose build` | Compose 환경 이미지 빌드 | `docker-compose build web` |
| `docker-compose restart <service>` | Compose 서비스 재시작 | `docker-compose restart web` |

---

## 🔧 유틸리티 / 정보 확인

| 명령어 | 설명 | 예시 |
|--------|------|------|
| `docker version` | Docker 버전 확인 | `docker version` |
| `docker info` | Docker 시스템 정보 확인 | `docker info` |
| `docker stats` | 컨테이너 리소스 사용량 실시간 확인 | `docker stats` |
| `docker top <container>` | 컨테이너 프로세스 확인 | `docker top web` |
| `docker diff <container>` | 컨테이너 파일 시스템 변경 확인 | `docker diff web` |

---

# 🛳 Docker Image & Container Transfer Guide

> Docker 이미지와 컨테이너를 파일로 내보내고 가져오는 명령어 정리

## 1️⃣ 이미지 단위 이동: `save` / `load`

| 명령어 | 용도 | 설명 | 예시 |
|--------|------|------|------|
| `docker save <image> -o <file>` | 이미지 내보내기 | 로컬 이미지를 tar 파일로 저장 | `docker save myapp -o myapp.tar` |
| `docker load -i <file>` | 이미지 가져오기 | tar 파일에서 로컬 이미지로 복원 | `docker load -i myapp.tar` |

**💡 요약**  
- 이미지 단위 이동, 원본 이미지 정보 보존  
- 배포, 백업, 다른 환경으로 이전 시 유용

## 2️⃣ 컨테이너 단위 이동: `export` / `import`

| 명령어 | 용도 | 설명 | 예시 |
|--------|------|------|------|
| `docker export <container> -o <file>` | 컨테이너 내보내기 | 실행 중 또는 종료된 컨테이너를 tar 파일로 내보냄 | `docker export web -o web.tar` |
| `docker import <file>` | 컨테이너 가져오기 | export한 컨테이너 파일을 이미지로 변환 | `docker import web.tar webimage` |

**💡 요약**  
- 컨테이너 단위 이동, 실행 상태 일부 포함 가능  
- 원본 컨테이너 메타 정보(환경 변수, 볼륨 연결 등)는 일부 손실 가능  

## 🔹 핵심 차이

| 구분 | save/load | export/import |
|------|-----------|---------------|
| 대상 | 이미지(Image) | 컨테이너(Container) |
| 보존 | 원본 이미지 그대로 | 컨테이너 상태 일부만 포함 |
| 사용 용도 | 배포, 백업 | 상태 이전, 간단한 이미지 생성 |