# Aurora PostgreSQL과 Amazon S3 Tables 연동 프리뷰

- 정리일 2026-12-03
- 발표일 2026-12-02
- [AWS What's New 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-s3-tables-preview/)

## 핵심 내용

AWS가 Aurora PostgreSQL의 운영 데이터를 Amazon S3 Tables의 Apache Iceberg 테이블로 지속 복제하는 관리형 연동을 프리뷰로 공개했다. 원본 클러스터와 대상 테이블 버킷을 지정하고 복제 범위를 정하면 초기 동기화가 시작된다. 이후 지원되는 삽입, 수정, 삭제, 스키마 변경이 대상으로 전달된다. AWS는 변경 내용을 수분 내에 분석할 수 있다고 설명한다. [AWS 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/aurora-postgresql-s3-tables-preview/)

## 왜 중요한가

주문 처리 서비스는 Aurora를 계속 사용하면서, 분석팀은 Iceberg 복제본에서 주문 데이터와 다른 데이터 레이크 데이터를 결합할 수 있다. 보고서나 대시보드의 반복 쿼리를 분석 계층에 두면 운영 DB가 처리하는 분석 부하를 줄일 수 있다.

## 서비스·아키텍처 관점

Aurora PostgreSQL은 트랜잭션을 처리하고, 같은 리전의 S3 Tables는 분석용 복제 데이터를 저장한다. 분석팀은 Amazon Athena, Amazon EMR 또는 호환되는 Iceberg 엔진으로 이 데이터를 조회한다. 조회 엔진이 업데이트와 삭제를 반영하는 Iceberg v2 equality delete 파일을 지원하는지 확인한다. AWS 발표 기준 엔진 범위는 16.4 이상, 17.4 이상, 18.3 이상이며, 도입 시 리전별 지원 버전을 확인한다. [Aurora 연동 제한 사항](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/zero-etl.reqs-lims.html)

## 보안 관점

복제 범위를 데이터베이스, 스키마, 테이블 수준으로 제한할 수 있고, 개인정보가 있는 열은 원본에서 필터링할 수 있다. 팀별로 공개 가능한 행이 다르다면 대상의 조회 권한을 별도로 설계한다. 이 연동의 복제 필터는 열 수준까지 지원한다. [Aurora 연동 제한 사항](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/zero-etl.reqs-lims.html)

## 운영 관점

- 초기 동기화가 끝나는 시간과 이후 변경 사항이 분석 쿼리에 반영되는 시간을 따로 측정한다.
- 검증 환경에서 행 수정·삭제와 스키마 변경이 대상 테이블과 대시보드에 예상대로 반영되는지 확인한다.
- 스냅샷 복원이나 특정 시점 복구로 새 클러스터를 만들면 기존 연동을 상속하지 않으므로, 복구 절차에 연동 재생성과 데이터 확인을 포함한다. [복구 및 업그레이드 제한](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/zero-etl.reqs-lims.html)

## 시험 관점

Aurora PostgreSQL은 운영 트랜잭션, S3 Tables는 Iceberg 테이블 저장, Athena는 분석 쿼리와 연결한다. 지속 복제에는 반영 지연이 생길 수 있으므로, 분석 화면에서 최신 데이터의 기준 시점을 확인하는 설계를 함께 기억한다.

## 같이 보면 좋은 학습 포인트

- 초기 데이터 적재와 적재 이후 변경 복제의 차이를 정리한다.
- 테스트용 테이블에서 민감한 열을 제외하고, 조회 결과와 데이터 신선도를 확인한다.
- Iceberg v2에서 삭제 파일이 조회 결과에 어떻게 반영되는지 살펴본다. [Aurora 연동 제한 사항](https://docs.aws.amazon.com/AmazonRDS/latest/AuroraUserGuide/zero-etl.reqs-lims.html)

## 한 줄 정리

Aurora PostgreSQL과 S3 Tables의 관리형 연동은 선택한 운영 데이터를 Iceberg 테이블로 지속 복제해 데이터 레이크에서 분석할 수 있게 한다.
