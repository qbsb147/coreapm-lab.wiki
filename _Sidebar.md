# 🖥 APM 프로젝트 Wiki

<details>
  <summary style="margin:0; padding:0;"><h2 style="margin:0; font-size:1.4em;">🏗 아키텍처</h2></summary>
  <ul style="margin:0.3em 0 0.8em 1.5em; padding:0; list-style:none;">
    <li style="margin:0.2em 0;"><h3 style="margin:0; font-size:1.1em;">📐 <a href="Architecture">전체 구조</a></h3></li>
    <li style="margin:0.2em 0;"><h3 style="margin:0; font-size:1.1em;">🧵 <a href="Architecture#threadlocal-traceid">ThreadLocal TraceId 관리</a></h3></li>
    <li style="margin:0.2em 0;"><h3 style="margin:0; font-size:1.1em;">⚡ <a href="Architecture#aop-performanceaspect">AOP PerformanceAspect</a></h3></li>
  </ul>
</details>

<details>
  <summary style="margin:0; padding:0;"><h2 style="margin:0; font-size:1.4em;">🛠 구현 단계</h2></summary>
  <ul style="margin:0.3em 0 0.8em 1.5em; padding:0; list-style:none;">
    <li style="margin:0.2em 0;"><h3 style="margin:0; font-size:1.1em;">🧵 <a href="Implementation#traceid-관리">TraceId 관리</a></h3></li>
    <li style="margin:0.2em 0;"><h3 style="margin:0; font-size:1.1em;">⚡ <a href="Implementation#performanceaspect-구현">PerformanceAspect 구현</a></h3></li>
    <li style="margin:0.2em 0;"><h3 style="margin:0; font-size:1.1em;">📊 <a href="Implementation#메트릭-수집-및-로깅">메트릭 수집 및 로깅</a></h3></li>
    <li style="margin:0.2em 0;"><h3 style="margin:0; font-size:1.1em;">📈 <a href="Implementation#대시보드-시각화">대시보드/시각화</a></h3></li>
    <li style="margin:0.2em 0;"><h3 style="margin:0; font-size:1.1em;">🏋️ <a href="Implementation#부하-테스트">부하 테스트</a></h3></li>
  </ul>
</details>

<details>
  <summary style="margin:0; padding:0;"><h2 style="margin:0; font-size:1.4em;">💻 학습 & 구현 경험</h2></summary>
  <ul style="margin:0.3em 0 0.8em 1.5em; padding:0; list-style:none;">
    <li style="margin:0.2em 0;"><h3 style="margin:0; font-size:1.1em;">🕵️‍♂️ <a href="Code#Spring-AOP">Spring AOP 요청 추적/성능 로깅</a></h3></li>
    <li style="margin:0.2em 0;"><h3 style="margin:0; font-size:1.1em;">⚡ <a href="Code#performanceaspect-예시">PerformanceAspect 예시</a></h3></li>
  </ul>
</details>

<details>
  <summary style="margin:0; padding:0;"><h2 style="margin:0; font-size:1.4em;">🚀 향후 확장</h2></summary>
  <ul style="margin:0.3em 0 0.8em 1.5em; padding:0; list-style:none;">
    <li style="margin:0.2em 0;"><h3 style="margin:0; font-size:1.1em;">🔄 <a href="Future#비동기-처리">비동기 처리</a></h3></li>
    <li style="margin:0.2em 0;"><h3 style="margin:0; font-size:1.1em;">🌐 <a href="Future#distributed-tracing">Distributed Tracing</a></h3></li>
    <li style="margin:0.2em 0;"><h3 style="margin:0; font-size:1.1em;">🔔 <a href="Future#사용자-정의-메트릭-알람">사용자 정의 메트릭/알람</a></h3></li>
  </ul>
</details>