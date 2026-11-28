# Amazon Neptune Analytics, Graph Sessions 출시

- 정리일 2026-11-29
- 발표일 2026-11-27
- [AWS What's New 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/11/amazon-neptune-graph-sessions-generally-available/)

## 핵심 내용

Neptune Graph Sessions는 실행 빈도가 일정하지 않은 그래프 분석에 맞춘 Neptune Analytics의 컴퓨팅 모드다. 그래프를 만들 때 작업 메모리의 시작 크기로 4 또는 8 s-NCU를 선택한다. 데이터 적재와 쿼리 처리에 필요한 메모리가 늘어나면 시작 크기의 최대 두 배까지 사용할 수 있다. [Graph Sessions 동작과 과금](https://docs.aws.amazon.com/neptune-analytics/latest/userguide/graph-sessions.html)

트래픽이 15분 동안 없으면 세션이 자동으로 중지된다. 그래프 데이터와 벡터 인덱스, 설정은 유지된다. 다음 쿼리가 도착하면 조건을 충족하는 세션이 자동으로 재개된다. 중지 중에는 컴퓨팅 요금이 발생하지 않으며 저장 요금은 계속 적용된다. [자동 중지와 재개](https://docs.aws.amazon.com/neptune-analytics/latest/userguide/managing-sessions-auto-stop-start.html)

## 왜 중요한가

대화별 GraphRAG나 테넌트별 분석은 그래프를 만들어 둔 시간에 비해 실제 쿼리 시간이 짧을 수 있다. Graph Sessions를 사용하면 이런 그래프를 유지하면서 유휴 시간의 컴퓨팅 비용을 줄일 수 있다. 운영 비용을 추정할 때는 실행 시간과 보존 데이터의 저장 비용을 함께 계산한다. [Neptune Analytics 그래프 유형 선택](https://docs.aws.amazon.com/neptune-analytics/latest/userguide/gettingStarted-graph-types.html)

## 서비스·아키텍처 관점

예를 들어 사용자별로 관계 데이터를 조회하는 분석 앱은 사용자마다 그래프를 두고 openCypher로 질의할 수 있다. 사용자가 돌아오면 이전 그래프 상태에서 작업을 이어갈 수 있다. 응답 시간이 일정해야 하거나 그래프가 계속 사용되는 워크로드는 프로비저닝된 Neptune Analytics 그래프를 검토한다. [Neptune Analytics 그래프 유형 선택](https://docs.aws.amazon.com/neptune-analytics/latest/userguide/gettingStarted-graph-types.html)

## 보안 관점

쿼리로 세션을 자동 재개하는 호출자에게는 쿼리 권한과 `neptune-graph:StartGraph` 권한이 필요하다. 애플리케이션 역할에 접근이 필요한 그래프만 허용하고, 테넌트 식별자와 그래프의 연결을 애플리케이션에서도 검증한다. 중지 상태에서도 데이터가 보존되므로 보존 기간과 삭제 책임자를 정한다. [Graph Sessions 자동 재개 조건](https://docs.aws.amazon.com/neptune-analytics/latest/userguide/managing-sessions-auto-stop-start.html)

## 운영 관점

- 중지 뒤 첫 쿼리에는 재개 대기가 포함된다. AWS 문서의 재개 시간은 20초 미만이며, 애플리케이션에서 첫 쿼리의 지연과 타임아웃을 함께 검증한다. [자동 중지와 재개](https://docs.aws.amazon.com/neptune-analytics/latest/userguide/managing-sessions-auto-stop-start.html)
- 여러 테넌트가 동시에 접속하는 상황을 가정해 계정의 최대 활성 세션 할당량을 확인한다. 중지 중에도 저장 요금이 발생하므로 사용이 끝난 그래프의 보존 여부를 주기적으로 확인한다. [자동 중지와 재개](https://docs.aws.amazon.com/neptune-analytics/latest/userguide/managing-sessions-auto-stop-start.html)

## 시험 관점

그래프 분석은 Neptune Analytics, 트랜잭션 중심의 그래프 워크로드는 Neptune Database와 연결해 기억한다. Neptune Analytics에서는 사용량이 간헐적인 그래프에 Graph Sessions를, 지속적인 부하와 일정한 응답 지연이 필요한 그래프에 프로비저닝된 용량을 검토한다. [그래프 유형 선택 가이드](https://docs.aws.amazon.com/neptune-analytics/latest/userguide/gettingStarted-graph-types.html)

## 같이 보면 좋은 학습 포인트

- 같은 openCypher 쿼리를 세션 실행 중과 유휴 중지 직후에 보내 응답 시간을 비교한다.
- 4 s-NCU와 8 s-NCU의 시작 용량, 실행 중 컴퓨팅 요금, 중지 중 저장 요금을 비교한다. [Graph Sessions 과금 방식](https://docs.aws.amazon.com/neptune-analytics/latest/userguide/graph-sessions.html)

## 한 줄 정리

Neptune Graph Sessions는 유휴 시 그래프 데이터를 보존한 채 컴퓨팅을 중지하고, 다음 쿼리에서 다시 시작한다.
