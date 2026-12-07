# Amazon Athena, DuckDB 엔진 프리뷰 공개

- 정리일 2026-12-07
- 발표일 2026-12-01
- [AWS What's New 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb/)

## 핵심 내용

Amazon Athena가 오픈소스 분석 엔진 DuckDB를 프리뷰로 제공한다. Athena는 작은 쿼리를 단일 워커에서 실행하고, 데이터나 연산 규모가 큰 쿼리를 여러 워커에 분산한다. Apache Iceberg v3 테이블을 조회할 수 있고, 스트리밍 API나 ADBC 드라이버로 Apache Arrow 형식의 결과를 받을 수 있다. [Athena 릴리스 노트](https://docs.aws.amazon.com/athena/latest/ug/release-notes.html)

## 왜 중요한가

데이터 엔지니어는 로컬 DuckDB에서 SQL을 작성하고 Athena용 DuckDB 확장을 통해 더 큰 S3 데이터에 쿼리를 실행할 수 있다. AWS는 대규모 데이터에서 Athena 엔진 버전 3 대비 쿼리가 최대 2배 빨라지고 비용이 최대 50% 줄었다고 발표했다. 실제 효과는 팀의 대표 쿼리로 측정한다. [AWS 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/amazon-athena-now-powered-by-duckdb/)

## 서비스·아키텍처 관점

데이터는 S3에 두고, Athena 워크그룹에서 DuckDB 엔진을 선택해 SQL을 실행한다. Python 분석 앱처럼 결과를 이어서 처리하는 클라이언트는 ADBC로 Arrow 결과를 스트리밍할 수 있다. 기존 워크그룹을 전환하기 전에는 검증용 워크그룹에서 SQL 문법과 결과 데이터 타입을 비교한다. [Athena 프리뷰 제약 사항](https://docs.aws.amazon.com/athena/latest/ug/duckdb-considerations-limitations.html)

## 보안 관점

결과 스트리밍을 사용하는 앱에는 `athena:GetQueryResultStream` 권한이 필요하다. 프리뷰 도입 전에는 데이터 위치의 Lake Formation 등록 상태와 권한 구성을 확인한다. S3 경로를 직접 읽는 쿼리는 Glue Data Catalog 테이블 정책을 거치지 않으므로, 실행 역할이 접근할 수 있는 S3 경로도 점검한다. [Athena DuckDB 보안 및 권한](https://docs.aws.amazon.com/athena/latest/ug/duckdb-permissions.html)

## 운영 관점

- 동일한 입력 데이터로 엔진 버전 3과 DuckDB의 결과, 실행 시간, 비용을 비교한다.
- 프리뷰는 버지니아 북부, 오하이오, 오리건, 아일랜드, 도쿄 리전에서 제공된다. 연결할 CLI·SDK와 드라이버가 필요한 API를 지원하는지도 확인한다. [리전 및 가용성](https://docs.aws.amazon.com/athena/latest/ug/duckdb-availability.html)

## 시험 관점

S3는 데이터를 보관하고 Athena는 SQL을 실행한다. Iceberg는 데이터 레이크 테이블의 형식이며, Arrow는 분석 도구 사이에서 쿼리 결과를 전달하는 데 사용할 수 있는 형식이다. 워크그룹은 분석 팀별로 쿼리 실행 설정을 관리하는 단위다.

## 같이 보면 좋은 학습 포인트

- 같은 집계 쿼리를 두 엔진에서 실행해 SQL 문법, NULL 처리, 반환 타입을 비교한다.
- 테스트 역할을 만들어 쿼리 실행 권한과 결과 스트리밍 권한을 각각 검증한다. [Athena DuckDB 보안 및 권한](https://docs.aws.amazon.com/athena/latest/ug/duckdb-permissions.html)

## 한 줄 정리

Athena의 DuckDB 프리뷰는 S3 데이터에 DuckDB SQL을 실행하고, 큰 쿼리는 여러 워커로 분산하며, 결과를 Arrow로 전달할 수 있게 한다.
