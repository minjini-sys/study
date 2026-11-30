# Amazon Timestream for InfluxDB 3, 노드 역할별 인스턴스 크기 지원

- 정리일 2026-11-30
- 발표일 2026-11-27
- [AWS What's New 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/11/influxdb-heterogeneous-cluster/)

## 핵심 내용

Amazon Timestream for InfluxDB 3 Enterprise에서 쓰기, 읽기, 컴팩션을 담당하는 노드의 인스턴스 크기를 따로 선택할 수 있다. 클러스터를 만들거나 노드를 추가할 때 콘솔, AWS CLI 또는 SDK에서 설정한다. 이 기능은 Amazon Timestream for InfluxDB가 제공되는 모든 AWS 리전의 InfluxDB 3 Enterprise 클러스터에서 사용할 수 있으며, 선택한 인스턴스 크기에 따라 노드별 표준 요금이 적용된다.

## 왜 중요한가

시계열 데이터를 일정하게 수집해도 대시보드 조회는 특정 시간에 집중될 수 있다. 이 경우 읽기 노드의 메모리를 늘려 쿼리 캐시를 확보하고, 쓰기 노드는 현재 수집량에 맞춰 유지할 수 있다. 백그라운드 파일 병합이 지연될 때도 컴팩션 노드의 용량을 별도로 조정할 수 있다. [AWS 클러스터 FAQ](https://docs.aws.amazon.com/timestream/latest/developerguide/faq-clusters.html)

## 서비스·아키텍처 관점

배포 구성에서 노드 그룹별로 인스턴스 유형, 노드 수, 담당 기능을 지정한다. 예를 들어 센서 데이터를 수집하는 쓰기 그룹, 운영 대시보드에 응답하는 읽기 그룹, 저장된 파일을 병합하는 컴팩션 그룹을 두고 각각의 부하에 맞춰 크기를 정할 수 있다. 노드 크기를 키우는 수직 확장과 노드 수를 늘리는 수평 확장은 각각 처리 용량과 동시 요청 요구에 맞춰 검토한다. [InfluxDB 3 클러스터 구성](https://docs.aws.amazon.com/timestream/latest/developerguide/faq-clusters.html)

## 보안 관점

클러스터 용량을 조정할 때 인프라 관리 권한과 데이터 접근 권한을 각각 검토한다. 배포 역할의 AWS IAM 권한을 필요한 작업으로 제한하고, 클라이언트가 접속하는 VPC 경로와 보안 그룹, 애플리케이션이 사용하는 DB 토큰의 범위를 함께 점검한다.

## 운영 관점

- 쓰기 처리량과 오류율, 읽기 쿼리의 p95 지연과 동시 요청 수, 컴팩션 진행 상태를 기록해 병목이 있는 역할을 찾는다.
- 한 역할의 크기를 조정한 뒤 같은 부하에서 성능과 노드별 요금 합계를 비교한다.
- 배포 구성을 변경할 때 역할별 노드 제한과 클러스터 전체 노드 제한을 함께 확인한다. [AWS 클러스터 FAQ](https://docs.aws.amazon.com/timestream/latest/developerguide/faq-clusters.html)

## 시험 관점

시계열 워크로드에서 수집은 쓰기, 대시보드와 분석은 읽기, 파일 병합은 컴팩션과 연결해 기억한다. 인스턴스 크기 변경은 수직 확장이고, 노드 추가는 수평 확장이다. 역할별 크기 선택은 InfluxDB 3 Enterprise 클러스터의 배포 구성에서 적용한다.

## 같이 보면 좋은 학습 포인트

- 수집량, 시계열 카디널리티, 동시 쿼리 수가 각 노드의 용량 계획에 어떤 영향을 주는지 정리한다. [Amazon Timestream for InfluxDB 3 개발자 가이드](https://docs.aws.amazon.com/timestream/latest/developerguide/influxdb3.html)
- 동일한 부하를 가정해 모든 노드에 같은 크기를 적용한 경우와 읽기 노드만 키운 경우의 비용을 비교한다.

## 한 줄 정리

InfluxDB 3 Enterprise는 쓰기·읽기·컴팩션 노드의 크기를 개별 지정해 각 역할의 병목에 맞춰 용량을 조정할 수 있다.
