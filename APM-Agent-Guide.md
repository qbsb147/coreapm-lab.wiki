
# 📡 APM Agent Guide
## 📄 [공식 참고 문서](https://www.elastic.co/docs/reference/apm/agents/java/metrics#metrics-system)
> 해당 내용은 APM Java agent 내부 문서를 참고했습니다.

# 📊 System Metrics 정리

## 🖥️ CPU Metrics

* system.cpu.total.norm.pct : (percent) Idle(유휴시간)과 IOWait를 제외한 CPU 시간 비율을 코어 수로 정규화한 값
* system.process.cpu.total.norm.pct : (percent) 현재 프로세스 기준 CPU 사용량

## 💾 Memory Metrics

* system.memory.total : (bytes) 전체 시스템 메모리 크기

* system.memory.actual.free : (bytes) 실제 사용 가능한 메모리

  * Linux : 메모리 + 캐시 + 버퍼 포함
  * macOS : 사용 가능 메모리 + 비활성 메모리
  * Windows : 캐시/버퍼 제외

* system.process.memory.size : (bytes) 해당 프로세스가 사용하는 총 가상 메모리

## 📦 Cgroup(Control Group) Metrics (컨테이너 기준 성능)

👉 cgroup = Linux 기반 컨테이너(도커의 컨테이너와 비슷한 개념) 자원 제한 시스템

* system.process.cgroup.memory.mem.limit.bytes : (bytes) 컨테이너 메모리 제한값
* system.process.cgroup.memory.mem.usage.bytes : (bytes) 컨테이너 현재 메모리 사용량

# 🚀 JVM Metrics : 자바 가상 머신 성능 측정

## 🧠 JVM Memory : Java 힙/논힙 메모리 상태

* jvm.memory.heap.used : (bytes) 현재 사용 중인 힙 메모리
* jvm.memory.heap.committed : (bytes) JVM이 사용할 수 있도록 확보된 힙 메모리
* jvm.memory.heap.max : (bytes) 최대 힙 메모리 크기 (-1이면 제한 없음)

## 🧩 Heap Memory Pool : 힙 메모리 영역별 상태

* jvm.memory.heap.pool.used : (bytes) 특정 힙 메모리 풀 사용량

  * labels.name : 메모리 풀 이름 (예: G1 Eden Space, Survivor Space)

* jvm.memory.heap.pool.committed : (bytes) 해당 메모리 풀이 예약된 메모리

  * labels.name : 메모리 풀 이름

* jvm.memory.heap.pool.max : (bytes) 해당 메모리 풀 최대 크기

  * labels.name : 메모리 풀 이름

## 🧱 Non-Heap Memory : Metaspace / Code Cache 영역

* jvm.memory.non_heap.used : (bytes) 현재 사용 중인 논힙 메모리
* jvm.memory.non_heap.committed : (bytes) JVM이 확보한 논힙 메모리
* jvm.memory.non_heap.max : (bytes) 논힙 최대 크기 (-1이면 제한 없음)

## 🧩 Non-Heap Memory Pool : 논힙 세부 영역

* jvm.memory.non_heap.pool.used : (bytes) 특정 논힙 풀 사용량

  * labels.name : 메모리 풀 이름

* jvm.memory.non_heap.pool.committed : (bytes) 해당 풀 예약 메모리

  * labels.name : 메모리 풀 이름

* jvm.memory.non_heap.pool.max : (bytes) 해당 풀 최대 크기

  * labels.name : 메모리 풀 이름


## 🧵 JVM Thread : 스레드 상태

* jvm.thread.count : (int) 현재 실행 중인 JVM 스레드 수

## ♻️ Garbage Collection : GC 상태

* jvm.gc.count : (long) GC 발생 횟수

  * labels.name : GC 이름

* jvm.gc.time : (ms) GC 누적 시간

  * labels.name : GC 이름

* jvm.gc.alloc : (bytes) 힙 메모리 할당량 추정

## 📁 File Descriptor

* jvm.fd.used : 열린 파일 디스크립터 수
* jvm.fd.max : 최대 파일 디스크립터 수

# 🧩 JMX Metrics

## 🔌 JMX 개요

* JMX (Java Management Extensions)는 JVM 내부 상태를 외부에서 조회할 수 있는 표준 관리 인터페이스
* 주로 JVM 내부 메트릭 (GC, memory, thread 등)을 외부 툴로 노출하는 데 사용
* VisualVM이나 Jconsole과 같은 외부 도구와 달리 추가 자격 증명이나 JVM 매개변수 변경 없이 JMX 인터페이스에 직접 연결할 수 있음

## ⚙️ JMX 설정

* capture_jmx_metrics 옵션으로 수집 대상 지정

# 📊 Built-in Application Metrics

## 🧠 span.self_time

기간별 자체 시간을 추적하며 거래 분석 시각화의 기초가 된다.
시작되었지만 기록되지 않은 모든 span이 포함되며 중단되 span도 포함된다. 
중단된 스팬은 추적 데이터로 보고되지 않지만, 해당 스팬의 자체 시간은 여전히 sum.us, count에 반영된다.
이를 통해 스팬 제한과 관계없이 분석 시각화의 정확성이 유지된다.

## 📈 저장되는 값

(마지막 보고 이후의 값이다.)
* sum.us : span self time 총합 (microseconds, delta 값)
* count : span 개수 (delta 값)

👉 max/min 값은 저장하지 않음

## 🔍 분석 기준 (dimension)

> 이 기준에 따라 필터링 및 그룹화가 가능하다

* transaction.name : 트랜잭션 이름
* transaction.type : 요청 타입 (request 등)
* span.type : span 종류 (db, app, template 등)
* span.subtype : 세부 타입 (mysql 등)

### ⚙️에이전트를 지표 수집 용도로만 수집하기 

경우에 따라 에이전트를 사용하여 Java 코드 추적 없이 메트릭만 수집하고 전송하려는 경우가 있습니다. 이러한 경우 [instrument](https://www.elastic.co/docs/reference/apm/agents/java/config-core#config-instrument)구성 옵션을 false로 설정하면 됩니다. 이렇게 하면 에이전트가 애플리케이션에 미치는 영향을 최소화하면서도 메트릭을 수집하여 APM 서버로 전송합니다.  

Elastic APM Java 에이전트는 OpenTelemetry를 통해 정의된 메트릭 수집을 지원합니다.    

Elastic APM Java 에이전트를 사용하면 널리 사용되는 메트릭 수집 프레임워크인 [Micrometer를](https://micrometer.io/) 이용하여 사용자 지정 애플리케이션 메트릭을 추적할 수 있습니다.  

Micrometer에 등록된 메트릭은 MeterRegistry메모리에 집계되어 매분 보고됩니다 . 서비스 메타데이터와 타임스탬프를 기반으로 메트릭을 트레이스와 연관시킬 수 있습니다. 장점은 메트릭이 [샘플링 속도](https://www.elastic.co/docs/reference/apm/agents/java/config-core#config-transaction-sample-rate)[metrics_interval](https://www.elastic.co/docs/reference/apm/agents/java/config-reporter#config-metrics-interval) 의 영향을 받지 않고 일반적으로 더 적은 공간을 차지한다는 것입니다. 이는 모든 이벤트가 개별적으로 저장되지 않기 때문입니다.  

### ⚠️ 한계

metrics 추적은 특정 transaction의 값을 추적할 수 없다는 한계가 있습니다. 예를 들어 cpu가 느려지는 것을 확인할 순 있지만 어떤 요청에 의해 느려진 것인지 알 수가 없다는 겁니다.

### 📌 규칙 
- Micrometer의 metric 이름에서 .은 매핑 충돌 방지를 위해 _로 대체, 예 > dedot_custom_metrics
- histograms은 [DistributionSummary](https://www.javadoc.io/doc/io.micrometer/micrometer-core/latest/io/micrometer/core/instrument/DistributionSummary.md), [Timer](https://www.javadoc.io/doc/io.micrometer/micrometer-core/latest/io/micrometer/core/instrument/Timer.md), and [LongTaskTimer](https://www.javadoc.io/doc/io.micrometer/micrometer-core/latest/io/micrometer/core/instrument/LongTaskTimer.md) {각각 값 자체 측정, 시간 측정, 오래 걸리는 작업)은 히스토그램 매트릭을 세 가지 파생 메트릭으로 변환하여 지원됩니다. 예를 들어 DistributionSummary.builder("order").register(...).record(orderPrice)는 3가지 메트릭을 만듭니다. order.sum, order.count, order.histogram로 만듭니다.  

각 버킷들을 위한 values 배열과 각 버킷에 있는 샘플 갯수를 위한 counts 배열을 가집니다.  

### 🔁 여러 개의 MeterRegistry를 사용할 때
metrics는 meter id를 기준으로 중복된 데이터가 제거된다. 복합 meter registries가 여러 meter registry의 충돌이 일어날 때 경고 메세지가 표시됩니다.   

### 📈 CountingMode.CUMULATIVE를 사용할 때 
TSVB의 "긍정 비율"  집계를 사용하여 카운터를 비율로 변환할 수 있습니다. 하지만 time series를 고유하게 식별하는 차원 조합으로 그룹화해야 한다는 점을 기억해야합니다. host.name과 service.name 의 조합 혹은 kubernetes.pod.id의 조합일 수 있습니다.  

### 🚀기존 Micrometer setup을 활용하여 시작

agent를 연결하면 완료됩니다. agent는 모든 MeterRegistry instance를 자동으로 감지하고 모든 metric을 APM 서버로 보고합니다.  
애플리케이션이 이미 시작된 후 에이전트를 연결하는 경우, agent는 해당 인스턴스의 공개 method를 호출할 때 MeterRegistry를 감지합니다.  
하나의 CompoundMeterRegistry 내에서 여러 registry를 사용하는 경우, agent는 metrics 보고를 한 번 합니다.  

TSVB(시계열 데이터 시각화 도구)는 마이크로미터 메트릭에 권장되는 시각화 방식입니다.
- Sum : 비즈니스 지표에 유용합니다.
- Avarage : 일반적으로 성능 관련 지표에 사용됩니다.

일반적으로 metric은 Micrometer 레이블이나 APM agent가 이미 수집한 속성을 기준으로 그룹화됩니다.

## Spring Boot에서 micrometer 사용하기

```gradle
<dependency>
    <groupId>io.micrometer</groupId>
    <artifactId>micrometer-core</artifactId>
    <version>${micrometer.version}</version>
</dependency>
```

Micrometer 만들기 `MeterRegistry`  
```java
MeterRegistry registry = new SimpleMeterRegistry(new SimpleConfig() {

        @Override
        public CountingMode mode() {
            // to report the delta since the last report
            // this makes building dashbaords a bit easier
            return CountingMode.STEP;
        }

        @Override
        public Duration step() {
            // the duration should match metrics_interval, which defaults to 30s
            return Duration.ofSeconds(30);
        }

        @Override
        public String get(String key) {
            return null;
        }
    }, Clock.SYSTEM);
```

mode()
- CountingMode.STEP : 주기마다 증가량 기록
- CountingMode.CUMULATIVE : 계속 누적

step()
- Duration.ofSeconds(30) : 30초마다 집계 초기화

get() : 사용 X, 설정값 조회용   

Clock.SYSTEM : 시스템 시간 기준으로 측정

Spring Boot를 시작하는 가장 쉬운 방법은 Spring Boot Actuator에 대한 의존성을 추가하는 것입니다.

```properties
management.metrics.export.simple.enabled=true
management.metrics.export.simple.step=30s
management.metrics.export.simple.mode=STEP
```

이 섹션 리스트는 모두 지우너한다 Micrometer Meter 유형을 그리고 설명합니다 어떻게 그것들이 ElasticSearch documents를 매핑하는지

마이크로미터 labels 태그는 아래에 중첩됩니다.
```JSON
"labels": {
  "tagKey1": "tagLabel1",
  "tagKey2": "tagLabel2",
}
```

레이블은 다양한 차원에 따라 메트릭을 분류하는데 매우 유용합니다. 
레이블 개수에 상한선은 없지만, 레이블당 고유 값의 수가 많을수록 메모리 사용량, 인덱스 크기 및 쿼리 속도가 증가할 수 있다는 점에 유의해야합니다. 또한 매핑 폭발을 방지하기 위해 고유 태그 키의 개수를 제한해야 합니다.

측정기 유형에 따라 일부 특정기는 여러 개의 매트릭으로 Elasticsearch에 내보내질 수 있습니다.  

disable_metrics 옵션은 생성도니 필드가 아닌 메트릭의 원래 이름에 적용됩니다.  
따라서 모든 필드를 비활성화하거나 활성화해야합니다. 개별 필드는 비활성화 할 수 없습니다.  

# 📊 Micrometer → Elastic APM Metric 매핑 정리

## 🧭 1. 개요
Micrometer에서 생성된 Metric은 Elastic APM을 통해  
Elasticsearch에 저장될 때 **필드 형태로 변환**된다.

- ⏱ 모든 값은 **CountingMode.STEP 기준 → “구간(delta)” 값**
- 🏷 tag는 `labels` 필드로 매핑됨

## 📦 2. Meter Type별 매핑

### ⏱ 2.1 Timer
**설명**: 요청 시간 측정 (가장 많이 사용)

- `{name}.sum.us` 전체 실행 시간 합 (μs)
- `{name}.count` 실행 횟수

### 🔁 2.2 FunctionTimer
**설명**: 외부 값 기반 시간 측정

- `{name}.sum.us`
- `{name}.count`

### 🕒 2.3 LongTaskTimer
**설명**: 장시간 작업 측정

- `{name}.sum.us` 실행 중 작업 총 시간
- `{name}.count` 실행 중 작업 수

### 📊 2.4 DistributionSummary
**설명**: 데이터 크기 측정

- `{name}.sum` 총합
- `{name}.count` 횟수

### 📈 2.5 Gauge
**설명**: 현재 상태 값

- `{name}` 현재 값

### ➕ 2.6 Counter
**설명**: 증가 카운터

- `{name}` 카운트 값 (STEP 기준)

### 🔢 2.7 FunctionCounter
**설명**: 함수 기반 카운터

- `{name}`

## 🏷 3. Labels (Tag 매핑)

```json
{
  "labels": {
    "tagKey1": "tagValue1",
    "tagKey2": "tagValue2"
  }
}
```

👉 `.tag("key", "value")` → `labels.key = value`

## 🩺 4. Agent Health Metrics

### 📤 이벤트 상태
- `agent.events.total` 전송 시도 수
- `agent.events.dropped` 전송 실패 수

### 📦 큐 상태
- `agent.events.queue.min_size.pct`
- `agent.events.queue.max_size.pct`

### 🌐 네트워크
- `agent.events.requests.count`
- `agent.events.requests.bytes`

## ⚙️ 5. Agent 리소스 사용량

### 🔥 CPU
- `agent.background.cpu.total.pct`
- `agent.background.cpu.overhead.pct`

### 🧠 메모리 / 스레드
- `agent.background.memory.allocation.bytes`
- `agent.background.threads.count`
