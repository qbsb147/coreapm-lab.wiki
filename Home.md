# 🖥 APM 프로젝트

## 메인 화면

### 프로젝트 개요
- **목적**: Spring Boot 기반 애플리케이션에서 성능 모니터링, 로깅, 요청 추적을 구현하여 **개발자 역량 발달** 및 인터뷰 준비
- **최종 확장 목표**
  - 요청별 TraceId 추적과 메서드 실행 시간 측정 (ThreadLocal + AOP)
  - 실시간 메트릭 수집 및 시각화 (Prometheus + Grafana)
  - 부하 테스트 및 성능 검증 (k6)
- **주요 기능**
  - TraceId 기반 요청 추적
  - 메서드 실행 시간 기록 및 로그 수집
  - 메트릭 시각화와 대시보드

---

## 서브 페이지 구조

### 아키텍처
- Spring Boot 기반 구조
- ThreadLocal로 TraceId 관리
- AOP PerformanceAspect
- 로깅: SLF4J/Logback
- 메트릭 수집: Micrometer 또는 커스텀
- 시각화/대시보드: Prometheus + Grafana
- 부하 테스트: k6

### 구현 단계
1. TraceId 관리
2. PerformanceAspect 구현 (AOP @Around)
3. 메트릭 수집 및 로깅
4. 대시보드/시각화
5. 부하 테스트 및 성능 검증

### 코드 예시
- TraceId ThreadLocal 관리 예시
- PerformanceAspect @Around 예시

### 향후 확장
- 비동기 처리 및 Reactor/CompletableFuture 지원
- Distributed Tracing 연동 (Zipkin, Jaeger)
- 사용자 정의 메트릭, 알람 기능 추가