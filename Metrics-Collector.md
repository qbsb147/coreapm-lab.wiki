# 📊 API 성능 모니터링

### 개요
서비스의 API 요청 성능과 안정성을 실시간으로 추적합니다.
- 요청 처리 시 소요 시간과 오류 여부 기록
- 호출 횟수, 평균 처리 시간, 에러 횟수 통계 생성
- 기준 시간을 초과하는 요청 발생 시 즉시 알림

## 🧱 객체 선언

### ApiMetrics
- **데이터**: 총 소요 시간(totalTime), 호출 횟수(count), 에러 횟수(errorCount)
- **주요 기능**:  
  - record(duration, isError): 총 소요 시간 누적, 호출 횟수 증가, 오류 발생 시 errorCount 증가
  - getAverageTime(): 평균 처리 시간 계산 (totalTime / count)
  - getCount(), getErrorCount(): 호출/에러 횟수 조회


## 🗃️ 수집 도구

### MetricsCollector
- record(endpoint, duration, isError)  
  - endpoint 기준으로 Map<String, ApiMetrics>에 기록
  - 존재하지 않으면 새 ApiMetrics 생성, 있으면 값 누적
- getAllMetrics(): 모든 ApiMetrics 조회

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