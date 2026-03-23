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

여기서 우리가 사용할 메트릭은 3가지인데  
`Timer/Counter/Gauge` 이다.  
각각 의미를 설명하자면
* Timer: 걸린 시간을 뜻한다.
* Counter: 호출된 횟수이다.
* Gauge: 동시에 몇 개의 같은 명령이 실행 중인지를 나타낸다.

우리는 의미대로 값을 측정할 수 있도록 이제 코드를 Collector 내에 작성할 것이다.  
(특이한 건 각 측정 부분마다 값을 입력하는 방식이 다르다는 것이다.)  
  
### Timer
```java
public void record(String endpoint, long duration, boolean isError) {
    // 생략
        Timer.builder("api.response.time")
                .tag("endpoint", endpoint)
                .register(meterRegistry)
                .record(duration, TimeUnit.MILLISECONDS);
    // 생략
```
일단 알아야하는 사실은 걸린 시간을 나타내는 duration을 Timer에 그대로 넣어주면 된다는 것이다.  
여기서 builder()내에 매트릭 이름을 넣어주고 tag로 endpoint를 구분해준다.  
register 내에 PrometheusMeterRegistry(meterRegistry)를 넣어줌으로써 Prometheus 형식에 맞게 값이 나타나게 된다.  
그리고 record를 통해서 밀리초 단위로 나타낸다는 것을 정의한다.

### Counter
```java
meterRegistry.counter("api.call.count", "endpoint", endpoint);
```
매트릭 이름은 첫번째 인자로 들어가고 tags에 들어갈 값에 "endpoint"에 endpoint를 넣으면 endpoint 단위로 카운터가 증가하게 된다.
  
### Gauge
```java
    @PostConstruct
    public void initGauge(){
        Gauge.builder("api.current.requests", this, MetricsCollector::getCurrentRequests)
                .description("현재 처리 중인 API 요청 수")
                .register(meterRegistry);
    }
```
@PostConstruct를 통해 빈 초기화 직후 Gauge 메트릭을 등록하는 함수를 한 번 실행되도록 해준다.  
builder에 3가지 인자값이 들어오는데 순서대로 이름, 현재 객체, 나타낼 값(현재 요청 수)를 나타낸다.  
여기서는 설명이 추가되고 다른 메트릭과 마찬가지로 meterRegistry를 등록한다. 

콜렉터 안에 각 메트릭을 등록하기 위한 장치들을 설정했으니 이제 마지막으로    
Gauge에서 확인하는 값인 getCurrentRequests 내에 있는 값 currentRequests값을 조절하는 함수를 여기서 정의 해준다.
```java
    private final AtomicInteger currentRequests = new AtomicInteger();

    public void incrementAndGet(){
        currentRequests.incrementAndGet();
    }

    public void decrementAndGet(){
        currentRequests.decrementAndGet();
    }
```
여기서 동시성 문제로부터 예방하기 위해 int가 아닌 AtomicInteger를 썼다는 것을 알아두면 된다.

## 🧩 비즈니스 로직

### MetricsService
MetricsService 내에서 currentRequests 관련 함수들을 정의해두고  
우리가 호출할 서비스인 AsyncTestService에서 해당 함수들을 사용해준다.
```java
    public void incrementAndGet(){
        collector.incrementAndGet();
    }

    public void decrementAndGet(){
        collector.decrementAndGet();
    }
```
### AsyncTestService
```java
    @Async
    public CompletableFuture<String> asyncTask(String endpoint){

        metricsService.incrementAndGet();

        String traceId = ContextHolder.get().getTraceId();
        long start = System.nanoTime();
        boolean isError = false;
        try{
            Thread.sleep(5000);
            System.out.println("Async traceId = " + traceId);
            return CompletableFuture.completedFuture(traceId);
        }catch (Exception e){
            isError = true;
            throw new RuntimeException(e);
        }finally {
            long duration = (System.nanoTime() - start)/1_000_000;
            metricsService.record(endpoint, duration, isError);
            metricsService.decrementAndGet();
        }
    }
```
여기서 요청 수를 증가하고 감소하는 함수들을 메서드의 시작과 끝에 정의해준다.
그리고 중간에 `Thread.sleep(5000)`를 넣어줌으로써 과연 우리가 원하는 결과가 나올 것인지 확인하면 된다.

## 🎮 컨트롤러

- /async: 비동기 함수 실행
- /actuator/prometheus: actuator를 통해 prometheus로 전달된 내용
'/actuator/prometheus'는 우리가 구현하는 것이 아니고 기본적으로 주어지는 것이다.  

'/async'를 실행하고 나서 우리가 설정한 메트릭 이름을 조회하면 해당 결과값들을 확인할 수 있다.
필자는 `Gauge`까지 확인하기 위해 5초의 딜레이를 걸어주고 '/async'를 동시에 3번 요청한 뒤
곧바로 `/actuator/prometheus`를 확인해보았다.

### Counter의 내용
'api_call_count_total{endpoint="TestController.asyncTest()"} 3.0'

### Timer의 내용
'api_response_time_seconds_count{endpoint="TestController.asyncTest()"} 3'
'api_response_time_seconds_sum{endpoint="TestController.asyncTest()"} 0.002'

### Gauge의 내용
`# HELP api_current_requests 현재 처리 중인 API 요청 수`
`# TYPE api_current_requests gauge`
`api_current_requests 3.0`

