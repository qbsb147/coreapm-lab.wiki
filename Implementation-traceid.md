## 🧵 TraceId 관리 (ThreadLocal 기반 Context)
> 이 섹션에서는 Spring APM 프로젝트에서 요청별 TraceId를 ThreadLocal을 통해 관리하고, 비동기 환경에서도 안정적으로 전파되는 방법을 설명합니다.

> 해당 내용은 [Spring AOP](https://github.com/qbsb147/coreapm-lab/wiki/Code#Spring-AOP) 섹션에서 이어서 진행됩니다.

지난번 스레드로컬에 RequestContext객체를 넣어서 각 레이어를 지나갈 때마다 로그를 기록해 성능을 확인하는 것까지 구현했다. 
이번에는 @Async를 활용해 비동기 환경에서도 안정적으로 RequestContext