# 📊 매트릭 수집 및 관측성 구축

## 개요
API 호출에 대한 성능과 상태를 정량적으로 관측하기 위해 메트릭 수집 시스템을 구축한다.  
AOP를 활용하여 API 요청을 공통 지점에서 수집하고, Micrometer를 통해 Timer, Counter, Gauge 기반의 메트릭을 생성하였다.  
  
또한 Prometheus와 연동하여 외부 모니터링 시스템에서 활용 가능하도록 구성하였으며,  
기존 Map 기반 통계 구조를 병행하여 실시간 조회와 커스터마이징이 가능하도록 설계하였다.  
  
비동기(@Async) 환경에서도 메트릭이 정상적으로 수집되도록 검증하여,    
동시성 상황에서도 일관된 데이터 수집이 가능하도록 하였다.  

## 🗂 라이브러리(준비 도구)
### micrometer-core
Micrometer의 기본 기능을 제공하는 모듈이다.  
매트릭 수집 엔진으로서 실제 데이터를 측정하는 장치이다.  
### spring-boot-starter-actuator
계측기(actuator) 패키지이다. 보통 스프링부트에서 starter라하면 라이브러리, 의존성, 기본 설정을 한 번에 묶은 것을 뜻한다.  
이를 통해 측정된 결과를 확인할 수 있다.  
### micrometer-registry-prometheus
측정된 데이터를 prometheus로 보내는 파이프라인이다.  

## 🗃️ 수집 도구

### MetricsCollector
> 기존에 있던 이 클래스 내에 PrometheusMeterRegistry를 넣는다.
PrometheusMeterRegistry는 Micrometer가 수집한 데이터를 Prometheus 형식으로 저장/노출하는 객체이다.  
따라서 로그를 확인하면 표시되는 내용이 많은데 자세한 건 이따가 코드를 보여줌으로써 확인시켜주겠다.

여기서 우리가 측정할 내용은 3가지인데  
`Timer/Counter/Gauge` 이다.  
각각 의미를 설명하자면
* Timer: 걸린 시간을 뜻한다.
* Counter: 호출된 횟수이다.
* Gauge: 동시에 몇 개의 같은 명령이 실행 중인지를 나타낸다.

우리는 의미대로 값을 측정할 수 있도록 이제 코드를 Collector 내에 작성할 것이다.  
(특이한 건 각 측정 부분마다 값을 입력하는 방식이 다르다는 것이다.)  
```java
        Timer.builder("api.response.time")
                .tag("endpoint", endpoint)
                .register(meterRegistry)
                .record(duration, TimeUnit.MILLISECONDS);

## 🧩 비즈니스 로직

### MetricsService
- record(): Collector의 record 호출
- duration이 1초 이상이면 alertService.notify() 호출
- getMetrics(): Collector에서 모든 ApiMetrics 조회



## 🎮 컨트롤러

- /metrics: 전체 메트릭 조회
- /metrics/slow: 평균 처리 시간이 1초 이상인 요청만 조회

> 구현 효과: 이상 징후가 있는 URL 호출을 쉽게 식별하고, 성능 문제를 조기에 파악할 수 있음  
> 향후에는 record() 메서드를 Filter 또는 AOP에서 호출하도록 하여, 모든 API 요청에 대해 자동으로 성능을 기록하고 모니터링할 예정