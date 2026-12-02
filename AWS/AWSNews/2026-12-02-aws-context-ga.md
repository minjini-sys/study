# AWS Context 정식 출시

- 정리일 2026-12-02
- 발표일 2026-12-01
- [AWS What's New 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/)

## 핵심 내용

AWS가 AI 에이전트에 조직의 용어, 지표 계산 방식, 업무 규칙을 제공하는 AWS Context를 정식 출시했다. 이 서비스는 Amazon S3, AWS Glue Data Catalog, Amazon Redshift, SharePoint 등 기존 데이터와 지식 출처에 연결해 컨텍스트 그래프를 만든다. 에이전트는 Model Context Protocol(MCP) 도구를 통해 그래프를 검색하고 원본 데이터를 조회할 수 있다. 출시 리전은 버지니아 북부, 오리건, 아일랜드다. [AWS 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/)

## 왜 중요한가

예를 들어 영업팀과 재무팀이 각각 다른 기준으로 매출을 집계한다면, 데이터베이스의 테이블 이름만으로는 에이전트가 어떤 계산식을 써야 하는지 알기 어렵다. 조직이 관리하는 데이터 사전과 쿼리 예시를 함께 제공하면 에이전트가 어떤 정의와 출처를 사용했는지 검토하기 쉬워진다.

## 서비스·아키텍처 관점

데이터 담당자는 지표 정의와 조회 지침을 관리하고, 에이전트는 MCP를 통해 관련 정의를 찾은 뒤 연결된 데이터에 질의한다. 예를 들어 매출 보고 에이전트는 컨텍스트 그래프에서 순매출 정의를 찾고, Redshift에서 수치를 조회한 뒤 사용한 출처를 응답에 포함할 수 있다. AWS는 Bedrock AgentCore, AWS Quick, Kiro 등에서 MCP를 통한 연결을 안내한다. [AWS 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/)

## 보안 관점

AWS에 따르면 에이전트는 사용자가 볼 수 있는 정보에만 접근하며, 응답에는 사용한 데이터와 문서의 출처가 표시된다. 도입 시 같은 질문을 서로 다른 권한의 테스트 사용자로 실행해 접근 범위가 기대와 일치하는지 확인하고, 검토자가 응답에서 원본 근거를 추적할 수 있는지 점검한다. [AWS 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/)

## 운영 관점

- 자주 사용하는 용어와 지표부터 등록하고, 계산 정의를 변경할 때는 사람 검토를 포함한 큐레이션 정책을 적용한다.
- 대표 질문을 평가 테스트에 넣고, 정의나 데이터 출처가 바뀔 때 정답과 출처를 함께 검증한다.
- 온톨로지, 에이전트 피드백을 활용한 학습, 일부 추가 커넥터는 발표 시점에 프리뷰다. 설계에 필요한 기능과 대상 리전의 지원 상태를 확인한다. [AWS 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-context-is-now-generally-available/)

## 시험 관점

데이터 카탈로그의 메타데이터, 조직의 용어와 계산 규칙, 에이전트의 도구 연결을 구분해 기억한다. 이 구성에서 AWS Glue Data Catalog는 연결할 수 있는 메타데이터 출처이고, AWS Context는 업무 정의를 제공하며, MCP는 에이전트가 검색과 조회 도구를 호출하는 인터페이스다.

## 같이 보면 좋은 학습 포인트

- 매출처럼 해석이 달라질 수 있는 지표를 골라 정의, 계산 예시, 출처, 승인 담당자를 정리한다.
- 같은 질문에 권한이 다른 사용자가 받을 수 있는 응답을 작성하고, 검증 기준에 접근 범위와 출처를 포함한다.

## 한 줄 정리

AWS Context는 조직의 업무 정의와 데이터 출처를 연결해 여러 에이전트가 같은 기준으로 데이터를 조회하고 응답의 근거를 제시하도록 돕는다.
