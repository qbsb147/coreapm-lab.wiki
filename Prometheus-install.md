> 일단 지금은 환경상 Docker 설치가 안돼서 로컬에서 해당 프로그램을 설치했습니다. 환경이 갖춰지면 Docker를 사용해서 다시 환경을 구성할 계획입니다.

## 🗄 Promethes 설치 및 실행
### Promethes 다운로드
👉 [Promethes 다운로드](https://prometheus.io/download/)

안정된 버전 :  
LTS 버전으로 설치  
환경에 맞게 설치  

## ⚙ 환경설정
설치된 폴더 경로로 가서 `prometheus.yml` 파일을 연다 
```yml
scrape_configs:
  # The job name is added as a label `job=<job_name>` to any timeseries scraped from this config.
  - job_name: "spring-apm"

    metrics_path: "/actuator/prometheus"
    # metrics_path defaults to '/metrics'
    # scheme defaults to 'http'.

    static_configs:
      - targets: ["localhost:8080"]
       # The label name is added as a label `label_name=<label_value>` to any timeseries scraped from this config.
        labels:
          app: "prometheus"
```
윗부분을 찾아서 위처럼 jop_name를 설정해주고 metrics_path를 우리가   
[📊 매트릭 수집 및 관측성 구축](https://github.com/qbsb147/coreapm-lab/wiki/Metrics-Collection-and-Observability)에서 결과값을 확인했던 주소값 `/actuator/prometheus`를 입력해준다.   
그리고 targets를 `localhost:8080`로 설정해주면 된다.

