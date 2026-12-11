# Amazon S3 Vectors, 서버 액세스 로깅 지원

- 정리일 2026-12-12
- 발표일 2026-12-11
- [AWS What's New 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-s3-vectors-server-access-logging/)

## 핵심 내용

Amazon S3 Vectors가 벡터 버킷의 서버 액세스 로깅을 지원한다. 로깅을 켜면 버킷과 그 안의 벡터 인덱스에 대한 요청 기록이 같은 AWS 계정과 리전의 S3 범용 버킷으로 전달된다. 로그에는 요청자, 작업, 인덱스, 응답 상태, 처리 시간 등이 포함된다. 쿼리 기록에는 검색 벡터, 검색 텍스트, 메타데이터 필터, 페이지네이션 토큰의 포함 여부도 나타난다. [AWS 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-s3-vectors-server-access-logging/)

## 왜 중요한가

여러 애플리케이션이 같은 벡터 인덱스를 조회하면, 오류나 요청량 증가가 발생했을 때 어떤 호출 경로부터 조사할지 결정하기 어렵다. 요청자와 작업별로 로그를 집계하면 쓰기와 검색 중 어느 쪽에서 변화가 생겼는지 확인할 수 있다.

## 서비스·아키텍처 관점

벡터 버킷은 애플리케이션의 검색 데이터를 보관하고, 범용 버킷은 분석할 액세스 로그를 받는다. 여러 벡터 버킷의 로그를 한 범용 버킷으로 모을 때는 원본별로 접두사를 지정한다. 기존 S3 서버 액세스 로그와 같은 공백 구분 형식을 사용하므로 Athena나 DuckDB에서 분석할 수 있다. [S3 Vectors 로그 대상과 접두사](https://docs.aws.amazon.com/AmazonS3/latest/API/API_S3VectorBuckets_LoggingEnabled.html)

## 보안 관점

로그를 읽을 수 있는 역할을 운영·감사 담당자로 제한한다. 대상 범용 버킷을 선택할 때는 기본 SSE-KMS·DSSE-KMS와 S3 Object Lock에 대한 제약을 확인한다. 로그를 암호화하거나 장기 보존해야 한다면 이 제약을 조직의 보안 기준과 대조한다. [로그 수신 버킷 요건](https://docs.aws.amazon.com/AmazonS3/latest/API/API_S3VectorBuckets_LoggingEnabled.html)

## 운영 관점

- 테스트 요청을 보내 대상 버킷의 로그가 도착하는지 확인하고, 일자·인덱스·응답 상태별로 요청을 집계한다.
- 대상 버킷에서 Requester Pays 설정을 확인한다. 설정이 켜져 있으면 로그가 전달되지 않는다. [S3 Vectors 로깅 API](https://docs.aws.amazon.com/AmazonS3/latest/API/API_S3VectorBuckets_LoggingEnabled.html)
- 로그 전달에는 추가 요금이 없다. 로그 보존 기간은 저장 비용과 감사에 필요한 기간을 고려해 정한다. [AWS 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-s3-vectors-server-access-logging/)

## 시험 관점

원본은 벡터 버킷이고, 로그 목적지는 같은 계정과 리전의 범용 버킷이다. 로깅 설정, 로그 조회 권한, 저장 비용은 각각 확인한다.

## 같이 보면 좋은 학습 포인트

- 두 테스트 인덱스를 조회한 뒤 로그에서 요청자, 작업, 응답 상태가 어떻게 기록되는지 확인한다.
- 날짜별 접두사로 범위를 제한한 집계와 전체 로그를 읽는 집계의 스캔량을 비교한다.

## 한 줄 정리

S3 Vectors의 서버 액세스 로깅을 켜면 벡터 인덱스 요청을 범용 S3 버킷에 기록해 감사와 운영 분석에 활용할 수 있다.
