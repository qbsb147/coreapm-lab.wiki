# 🧪 k6 부하 테스트 및 대시보드 고도화
## 개요
K6로 API요청을 자동화한 후 이를 Grafana로 관측을 실습화해본다.

## K6
K6를 사용하기 위해서는 이는 클라이언트의 요청임으로 자바스크립트를 사용해야한다.  

`choco install k6`를 관리자권한으로 PowerShell를 실행 후 실행시킨다.  

테스트를 하는데 굳이 새로운 프로젝트를 만들 필요는 없으므로 기존 프로젝트의 root 위치에서 load-tests폴더를 생성한 뒤 `load_test.js`, `uuid.js`를 만들어준다.  
### load_test.js
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Trend, Counter } from 'k6/metrics';
import { uuidv4 } from './uuid.js';

// 커스텀 메트릭 (APM 연동용)
let apiResponseTime = new Trend('api_response_time', true);
let totalRequests = new Counter('total_requests');

// 부하 단계(stages)
export let options = {
    stages: [
        { duration: '30s', target: 10 },  // 점진적 Ramp-up
        { duration: '1m', target: 50 },   // 유지
        { duration: '30s', target: 0 },   // Ramp-down
    ],
};

export default function () {
    const rand = Math.random();

    let type;
    if (rand < 0.7) type = 'fast';
    else if (rand < 0.95) type = 'slow';
    else type = 'error';

    const url = `http://localhost:8080/async?type=${type}`
    const res = http.get(url, {
        headers: {
            'X-Trace-Id': uuidv4()
        }
    }); // 테스트 대상 API
    check(res, { 'status was 200': (r) => r.status === 200 });

    // 메트릭 기록
    apiResponseTime.add(res.timings.duration);
    totalRequests.add(1);

    sleep(1); // 사용자 간격
}
```
### uuid.js
```javascript
export function uuidv4() {
    return 'xxxxxxxx-xxxx-4xxx-yxxx-xxxxxxxxxxxx'.replace(/[xy]/g, function(c) {
        const r = Math.random() * 16 | 0;
        const v = c === 'x' ? r : (r & 0x3 | 0x8);
        return v.toString(16);
    });
}
```
여기서 uuid는 요청마다를 식별하기위한 고유키로 사용된다. 이는 헤더에 `X-Trace-Id`의 값으로 들어갈 것이다.   

```javascript
let apiResponseTime = new Trend('api_response_time', true);
let totalRequests = new Counter('total_requests');
```
- Trend는 k6에서 연속 값 변화를 추적하고 통계를 계산하는 매트릭이다.
- Counter는 k6에서 단순 누적 카운트이다.

```javascript
export let options = {
    stages: [
        { duration: '30s', target: 10 },  // 점진적 Ramp-up
        { duration: '1m', target: 50 },   // 유지
        { duration: '30s', target: 0 },   // Ramp-down
    ],
};
```
1. 30초간 점진적으로 가상 사용자 수를 10명까지 점진적으로 증가
2. 이후 1분 동안 10 -> 50명 증가
3. 이후 30초간 50 -> 0명 감소

```javascript
export default function () {
    const rand = Math.random();

    let type;
    if (rand < 0.7) type = 'fast';
    else if (rand < 0.95) type = 'slow';
    else type = 'error';

    const url = `http://localhost:8080/async?type=${type}`
    const res = http.get(url, {
        headers: {
            'X-Trace-Id': uuidv4()
        }
    }); // 테스트 대상 API
    check(res, { 'status was 200': (r) => r.status === 200 });

    // 메트릭 기록
    apiResponseTime.add(res.timings.duration);
    totalRequests.add(1);

    sleep(1); // 사용자 간격
}
```
- type : 임시 요청을 보냄 -> 전체 요청 중 70%는 빠른 요청, 25%는 느린 요청, 5%는 에러 요청
- check : 해당 요청을 보내고 응답이 예상대로 왔는지 확인 -> k6 결과 통계에 반영
- apiResponseTime로 요청별 응답 시간 기록, totalRequests로 요청 건수 누적
- sleep(1) : 사용자 요청 간의 시간 간격

## 🧩Service
### service에서 요청마다의 응답시간 및 응답값을 다르게 해서 보내는 걸 구현해준다.
```javascript
    @Async
    public CompletableFuture<String> asyncTask(String type){

        metricsService.incrementAndGet();

        String traceId = ContextHolder.get().getTraceId();
        try{
            System.out.println("Async traceId = " + traceId);
            if("fast".equals(type))
                Thread.sleep(100);
            else if("slow".equals(type))
                Thread.sleep(500);
            else throw new RuntimeException();
            return CompletableFuture.completedFuture(traceId);
        }catch (Exception e){
            throw new RuntimeException(e);
        }finally {
            metricsService.decrementAndGet();
        }
    }
```

## 🎮 Controller
### 비동기의 반환값이 들어올 때 값을 반환하도록 한다.
- 기존 코드
```javascript
    @GetMapping("/async")
    public String asyncTest(@RequestParam String type){
        asyncTestService.asyncTask(type);
        return "async started";
    }
```
이는 비동기 요청을 보낸 후 비동기의 반환값을 기다리지 않기 때문에 즉각 반환한다. 따라서 Thread.sleep이 의미가 없어진다.
- 수정된 코드
```javascript
    @GetMapping("/async")
    public String asyncTest(@RequestParam String type){
        try {
            return asyncTestService.asyncTask(type).get();
        } catch (InterruptedException e) {
            throw new RuntimeException(e);
        } catch (ExecutionException e) {
            throw new RuntimeException(e);
        }
    }
```
`.get()`를 통해 비동기 요청의 값이 반환되면 return 된다.   
이를 통해 여러 스레드를 사용할 수 있다.

## ✅ 결과확인
`k6 run load-tests/load_test.js`를 터미널에서 프로젝트 루트 경로에 입력하면
```cmd
  █ TOTAL RESULTS

    checks_total.......: 1939   16.127499/s
    checks_succeeded...: 95.15% 1845 out of 1939
    checks_failed......: 4.84%  94 out of 1939

    ✗ status was 200
      ↳  95% — ✓ 1845 / ✗ 94

    CUSTOM
    api_response_time..............: avg=400.94ms min=1.59ms   med=312.68ms max=1.65s p(90)=851.49ms p(95)=1.01s
    total_requests.................: 1939   16.127499/s

    HTTP
    http_req_duration..............: avg=400.94ms min=1.59ms   med=312.68ms max=1.65s p(90)=851.49ms p(95)=1.01s
      { expected_response:true }...: avg=411.52ms min=100.39ms med=330.55ms max=1.65s p(90)=858.69ms p(95)=1.01s
    http_req_failed................: 4.84%  94 out of 1939
    http_reqs......................: 1939   16.127499/s

    EXECUTION
    iteration_duration.............: avg=1.4s     min=1s       med=1.31s    max=2.65s p(90)=1.85s    p(95)=2.01s
    iterations.....................: 1939   16.127499/s
    vus............................: 1      min=1          max=50
    vus_max........................: 50     min=50         max=50

    NETWORK
    data_received..................: 300 kB 2.5 kB/s
    data_sent......................: 262 kB 2.2 kB/s
```
이렇게 결과가 나온 것을 확인할 수 있다.

```cmd
    checks_total.......: 1939   16.127499/s
    checks_succeeded...: 95.15% 1845 out of 1939
    checks_failed......: 4.84%  94 out of 1939
```
총 요청수, 성공률, 실패률
```cmd
api_response_time..............: avg=400.94ms min=1.59ms   med=312.68ms max=1.65s p(90)=851.49ms p(95)=1.01s
```
응답 시간 - 평군, 최소, 중간, 최대, 이상 제외(상위 10% 제외, 상위 5% 제외)  

어쨌거나 중요한 건 실제 로직이 소요된 시간만큼 시간이 걸린 뒤에 값이 반환되었다는 사실이다.  

## Grafana 확인
중요한 건 우리는 이를 통해 Grafana에서 시각 정보화 혹은 알림 받기를 해야한다.  
K6의 결과값으로는 우리는 통계를 볼 수 없다.  

이를 전역적으로 관측하기 위해서는 AOP를 사용해야하는데 그 전에 우리는 해야할 작업이 있다.  

전에 앞서 클라이언트에서 요청을 보낼 때 각 요청을 구별하기 위해 Trace-Id를 헤더에 넣어었다.  
그리고 RequestContext 객체를 필터에서 생성하는데 여기서 클라이언트에서 보낸 traceId 값을 꺼내서 traceId에 값을 넣고 startTime 값을 넣어주다.
```java
    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain)
            throws ServletException, IOException {

        if(request.getDispatcherType()==DispatcherType.REQUEST){
            String headerTraceId = request.getHeader("X-Trace-Id");
            String traceId = (headerTraceId != null && !headerTraceId.isBlank())
                    ? headerTraceId
                    : UUID.randomUUID().toString();
            long startTime = System.currentTimeMillis();

            ContextHolder.set(new RequestContext(traceId, startTime));
        }

        try {
            filterChain.doFilter(request, response);
```

우리는 다시 AOP로 돌아가봐야한다.  

여기서 좀 더 정밀한 측정을 위해 @Around를 확장하자
```java
    @Around("execution(* io.github.chance.coreapm.controller..*(..)) || " +
            "execution(* io.github.chance.coreapm.service..*(..))")
```
이제 controller, service 메서드가 실행될 때 각각을 측정해볼 것이다. 
여기서 filter에서 넣은 RequestContext를 활용하자

### endpoint
- 컨트롤러의 경우 /async와 같은 path
- 서비스 메서드는 클래스.메서드()

```java

    @Around("execution(* io.github.chance.coreapm.controller..*(..)) || " +
            "execution(* io.github.chance.coreapm.service..*(..))")
    public Object trace(ProceedingJoinPoint joinPoint) throws Throwable{

        RequestContext ctx = ContextHolder.get();
        if (ctx == null) {
            return joinPoint.proceed();
        }
        String traceId = ctx.getTraceId();

        String endpoint;
        ServletRequestAttributes attr =
                (ServletRequestAttributes) RequestContextHolder.getRequestAttributes();
        if (attr != null) {
            endpoint = attr.getRequest().getRequestURI();  // Controller
        } else {
            endpoint = joinPoint.getSignature().toShortString();  // Service / Async
        }


        long start = System.currentTimeMillis();

        try {
            Object result = joinPoint.proceed();
```

```java
            if(result instanceof CompletableFuture<?>){
                return ((CompletableFuture<?>)result)
                        .whenComplete((res, ex) -> {
                            long duration = System.currentTimeMillis() - start;
                            boolean isError = (ex != null);
                            metricsService.record(endpoint, duration, isError, traceId);
                        });
            }else {
                long duration = System.currentTimeMillis() - start;
                metricsService.record(endpoint, duration, false, traceId);
                return result;
            }
```
비동기의 경우 : `if(result instanceof CompletableFuture<?>){`  
CompletableFuture가 반환값을 채웠을 때의 시간을 측정
동기의 경우 : 기존대로 진행

이제 요청의 매트릭을 확인하기 위해 실행된 metricsService.record() 내부의 collector.record()를 다시 건들어줄 필요가 있다.  

일단 기존에 있었던
```java
        Timer.builder("api.response.time")
                .tag("endpoint", endpoint)
                .register(meterRegistry)
                .record(duration, TimeUnit.MILLISECONDS);
```
이 매트릭은 사용하지 않을 것이므로 주석처리하거나 지운다.

그리고 
```java
    public void record(String endpoint, long duration, boolean isError, String traceId) {
        getTimer(endpoint).record(duration, TimeUnit.MILLISECONDS);

        Counter callCounter = meterRegistry.counter("api.call.count", "endpoint", endpoint);
        callCounter.increment();

        if (isError) {
            Counter errorCounter = meterRegistry.counter("api.error.count", "endpoint", endpoint);
            errorCounter.increment();
        }

        if(duration>1000){
            alertService.notify(endpoint, duration);
        }
    }
```
getTimer 아래 코드는 따로 건들어주지 않는다.  
getTimer를 살펴보고 거기서  

```java
    private Timer getTimer(String endpoint){
        return timerMap.computeIfAbsent(endpoint, ep ->
                Timer.builder("api.duration")
                        .tag("endpoint", ep)
                        .publishPercentileHistogram()
                        .register(meterRegistry)
        );
    }
```
이 매트릭을 사용해보자   
computeIfAbsent를 통해 해당 엔드포인트의 매트릭이 없으면 매트릭 만들고 있다.
여기서 사용하는 매트릭은 Timer로 이름은 `api.duration`
endpoint에 태그를 달아주며 퍼센타일 히스토그램을 발행한다.
PercentileHistogram()은 버킷으로 나누어서 응답 시간의 분포를 쉽게 계산하고 시각화할 수 있도록 해준다.

히스토그램을 기반으로 퍼센타일(p50, p90, p95, p99 등) 계산 가능하고  
Prometheus에서 수집하면 각 bucket별 count로 히스토그램 생성하여  
Timer가 기록될 때, duration 값이 미리 정의된 구간(bucket) 안에 속하면 해당 bucket 카운트를 증가시킨다.  
버킷은 `0ms, 50ms, 100ms, 250ms, 500ms, 1000ms`와 같이 기본값으로 나뉘어질 수도 있고
`.serviceLevelObjectives()`를 사용하면 사용자 정의로 버킷을 나눌 수도 있다.

## 📈 Grafana
이제 그라파나에서 쿼리문마다 결과 차트를 확인해보자

### 최근 1분 평균
```promql
rate(api_duration_seconds_sum[1m])
/
rate(api_duration_seconds_count[1m])
```
<img width="304" height="225" alt="image" src="https://github.com/user-attachments/assets/1f6c5751-0ee0-4243-91a2-765f6e0190bb" />  

### 1분 간 요청 수
```promql
rate(api_duration_seconds_count[1m])
```
<img width="537" height="265" alt="image" src="https://github.com/user-attachments/assets/d5742bee-b79b-4db9-8d2c-5524e14dc585" />  

### 1분 간 p95 총 버킷
```promql
histogram_quantile(0.95,
  rate(api_duration_seconds_bucket[1m])
)
```
<img width="287" height="230" alt="image" src="https://github.com/user-attachments/assets/4e00ccde-d8ff-42ba-aaa2-060a0061d6de" />  

### 1분 간 p99 총 버킷
```promql
histogram_quantile(0.99,
  rate(api_duration_seconds_bucket[1m])
)
```
<img width="292" height="234" alt="image" src="https://github.com/user-attachments/assets/0f06f321-2343-4dce-a49b-41f6e6b23987" />  

### 1분 간 에러율
```promql
rate(api_error_count_total[1m])
/
rate(api_duration_seconds_count[1m])
```
<img width="286" height="245" alt="image" src="https://github.com/user-attachments/assets/c9bcee86-3d08-4e23-acb8-8281334f250f" />

### 모든 bucket 시계열 확인
```promql
api_duration_seconds_bucket
```
<img width="610" height="648" alt="image" src="https://github.com/user-attachments/assets/818570ab-8198-4a12-b64e-3b037e601cbf" />
