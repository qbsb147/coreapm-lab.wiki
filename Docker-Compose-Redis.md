# Redis Master-Slave Docker Compose 예제

## 설명

이 Compose 파일은 Redis Master와 Slave 구조를 구성하는 예제입니다.

* Master: 쓰기 및 읽기 가능
* Slave: Master를 복제하여 읽기 전용, Master 장애 시 데이터 참조 가능
* 환경변수, 네트워크, 볼륨 설정 포함
* 각 서비스와 옵션에 대한 설명 포함

---

```yaml
version: "3.9"

services:
  redis-master:
    image: redis:7.0
    container_name: redis-master
    ports:
      - "6379:6379"  # 호스트 6379 포트를 Master 컨테이너에 매핑
    volumes:
      - redis_master_data:/data  # Master 데이터 지속성
    command: ["redis-server", "--appendonly", "yes"]  # AOF(append-only file) 활성화로 데이터 지속성 확보
    networks:
      - redis-net

  redis-slave:
    image: redis:7.0
    container_name: redis-slave
    ports:
      - "6380:6379"  # Slave 컨테이너 접근용 포트 매핑
    depends_on:
      - redis-master  # Master가 먼저 시작되도록 순서 보장
    volumes:
      - redis_slave_data:/data  # Slave 데이터 지속성
    command: [
      "redis-server",
      "--slaveof", "redis-master", "6379",
      "--appendonly", "yes"
    ]  # Master를 복제하도록 설정
    networks:
      - redis-net

volumes:
  redis_master_data:  # Master 데이터 볼륨 정의
  redis_slave_data:   # Slave 데이터 볼륨 정의

networks:
  redis-net:
    driver: bridge  # Master와 Slave 간 통신을 위한 브리지 네트워크
```

## 각 항목 설명

* `version`: Compose 파일 버전. 최신 3.9 사용
* `services`: 컨테이너 단위 정의

  * `redis-master`: 쓰기/읽기 Master Redis 서버
  * `redis-slave`: 읽기 전용 Slave Redis 서버, Master 복제
* `container_name`: 컨테이너 명시적 지정
* `ports`: 호스트-컨테이너 포트 매핑
* `volumes`: 컨테이너 데이터 지속성 확보
* `command`: Redis 실행 옵션 지정

  * `--appendonly yes`: AOF 활성화, Master/Slave 모두 적용
  * `--slaveof redis-master 6379`: Slave가 Master를 복제하도록 지정
* `depends_on`: Slave가 Master 이후 시작되도록 설정
* `networks`: Master/Slave 통신용 네트워크
* `volumes`: Master/Slave 데이터 볼륨 정의
* `networks` 항목: 브리지 네트워크 사용, 컨테이너 간 통신 가능
