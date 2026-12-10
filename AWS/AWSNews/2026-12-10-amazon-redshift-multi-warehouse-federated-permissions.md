# Amazon Redshift, 여러 웨어하우스의 연동 권한 설정 간소화

- 정리일 2026-12-10
- 발표일 2026-12-09
- [AWS What's New 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/redshift-federated-permissions-multi-warehouse/)

## 핵심 내용

Amazon Redshift가 동일 AWS 계정의 여러 웨어하우스에서 사용할 연동 권한(federated permissions)의 설정을 간소화했다. Redshift Serverless 네임스페이스 또는 프로비저닝된 클러스터를 등록하고 원본에서 데이터 권한을 정의하면, Redshift가 웨어하우스 간 쿼리에도 해당 권한을 적용한다. 이번 발표에는 신뢰할 수 있는 자격 증명 전파(TIP)와 Redshift Serverless의 빠른 설정 환경 지원도 포함됐다. [AWS 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/redshift-federated-permissions-multi-warehouse/)

## 왜 중요한가

재무팀과 제품팀이 각자의 웨어하우스에서 같은 고객 데이터를 분석한다면, 데이터 소유 팀이 원본에서 접근 정책을 관리할 수 있다. 분석 웨어하우스가 늘어나도 정책 적용 위치가 일관되어 권한 변경을 검토하기 쉽다.

## 서비스·아키텍처 관점

데이터를 보유한 웨어하우스를 등록하면 등록된 데이터베이스가 계정 내 웨어하우스에서 자동으로 검색 가능해진다. 사용자는 자신의 웨어하우스에서 SQL을 실행하고, Redshift는 사용자의 자격 증명을 원격 웨어하우스로 전달한다. 원격 웨어하우스에서 정의한 권한이 쿼리에 적용된다. [Amazon Redshift 연동 권한 문서](https://docs.aws.amazon.com/redshift/latest/dg/federated-permissions.html)

## 보안 관점

원본 테이블 소유자는 사용자별 쿼리 결과를 확인하고, 필요한 경우 행 수준 보안과 동적 데이터 마스킹을 적용한다. TIP를 사용할 때는 원본 웨어하우스가 실제 사용자를 어떤 데이터베이스 사용자로 매핑하는지도 검증한다. [TIP 사용자 매핑 및 세분화된 접근 제어](https://docs.aws.amazon.com/redshift/latest/dg/federated-permissions.html)

## 운영 관점

- 소규모 검증 환경에서 생산자 웨어하우스 하나를 등록한 뒤, 별도의 웨어하우스에서 쿼리를 실행한다.
- 읽기 권한이 다른 사용자로 동일한 쿼리를 실행해 오류와 결과 범위가 정책에 맞는지 비교한다.
- 콘솔 또는 CLI에서 등록할 수 있으며, 적용 전에 대상 리전의 지원 여부를 확인한다. [AWS 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/redshift-federated-permissions-multi-warehouse/)

## 시험 관점

인증은 사용자의 신원을 확인하고, TIP는 그 신원을 서비스 간에 전달한다. 원본 웨어하우스의 데이터 권한은 해당 신원이 어떤 데이터를 조회할 수 있는지 결정한다.

## 같이 보면 좋은 학습 포인트

- 생산자 웨어하우스와 쿼리를 실행하는 웨어하우스의 책임을 정리한다. [Amazon Redshift 연동 권한 문서](https://docs.aws.amazon.com/redshift/latest/dg/federated-permissions.html)
- 행 수준 보안과 동적 데이터 마스킹을 함께 적용했을 때 테스트 사용자마다 어떤 행과 값이 보이는지 비교한다.

## 한 줄 정리

Redshift는 웨어하우스 간 쿼리에서 사용자 신원을 전달해 원본에서 정의한 데이터 권한을 적용한다.
