## 모니터링 및 알림 체계

| 구성 요소 | 설명 |
| --- | --- |
| **Prometheus** | FastAPI, Redis, GPU 서버의 exporter로부터 메트릭 수집 |
| **Grafana** | 성능 대시보드 |
| **Alertmanager** | 알림 조건 기반 Slack 전송 |
| **Slack** | 장애 발생 시 실시간 경보 수신 채널 |

[모니터링 대상 지표 목록과 수집/시각화 방법](https://github.com/100-hours-a-week/5-yeosa-wiki/wiki/%5BAI%5D-%EB%AA%A8%EB%8B%88%ED%84%B0%EB%A7%81-%EB%8C%80%EC%83%81-%EC%A7%80%ED%91%9C-%EB%AA%A9%EB%A1%9D%EA%B3%BC-%EC%88%98%EC%A7%91-%EC%8B%9C%EA%B0%81%ED%99%94-%EB%B0%A9%EB%B2%95)