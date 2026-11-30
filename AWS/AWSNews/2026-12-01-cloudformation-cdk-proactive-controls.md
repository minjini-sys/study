# AWS CloudFormation과 CDK, 데이터 보호용 사전 제어 확장

- 정리일 2026-12-01
- 발표일 2026-11-30
- [AWS What's New 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/11/cloudformation-cdk-proactive-controls/)

## 핵심 내용

AWS가 데이터 보호와 업무 연속성을 위한 관리형 사전 제어 88개를 추가했다. 이 제어는 CloudFormation 스택 작업에서 리소스 변경 전에 실행되며, CloudFormation을 통해 배포하는 AWS CDK와 AWS SAM에도 적용된다. 리소스 사용 여부를 검사하는 데이터 보호 제어는 계정마다 기본적으로 `WARN` 모드로 활성화된다. `WARN`은 검사 결과를 남기고 작업을 계속하며, `FAIL`은 위반이 감지되거나 검사를 완료할 수 없을 때 리소스 변경 전에 작업을 중단한다. [CloudFormation 데이터 보호 및 업무 연속성 제어](https://docs.aws.amazon.com/cloudformation-cli/latest/hooks-userguide/aws-managed-proactive-controls.html)

## 왜 중요한가

템플릿에서 아직 요청을 받고 있는 DynamoDB 테이블을 제거하면 변경 세트에 해당 테이블과 검사 결과가 표시된다. 배포 검토자는 템플릿의 삭제 계획과 실제 사용 신호를 함께 확인할 수 있다. [AWS 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/11/cloudformation-cdk-proactive-controls/)

## 서비스·아키텍처 관점

CloudFormation 변경 세트에서 생성·교체·삭제 예정 리소스를 확인하고, 사전 제어 결과를 배포 승인에 반영할 수 있다. 여러 계정과 리전에 같은 제어 설정을 적용할 때는 CloudFormation StackSets를 사용한다. [AWS 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/11/cloudformation-cdk-proactive-controls/)

## 보안 관점

사전 제어는 호출자의 권한으로 리소스 활동을 조회한다. 제어에 따라 `cloudwatch:GetMetricData` 또는 `iam:GetRole`이 필요하다. 배포 역할에 필요한 조회 권한을 확인한 뒤 `FAIL`을 적용하면 권한 부족으로 인한 배포 중단도 검증 환경에서 확인할 수 있다. [리소스 활동 조회 권한](https://docs.aws.amazon.com/cloudformation-cli/latest/hooks-userguide/aws-managed-proactive-controls.html)

## 운영 관점

- CloudFormation 콘솔이나 `DescribeEvents` API, CDK 배포 출력에서 검사 결과를 확인한다. [AWS 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/11/cloudformation-cdk-proactive-controls/)
- 사용 여부 제어는 대부분 최근 24시간을 살피며, IAM 역할과 S3 버킷 정책은 최근 7일을 살핀다. 월말 배치처럼 실행 간격이 긴 의존 작업은 운영 기록으로 별도 확인한다. [검사 기간 안내](https://docs.aws.amazon.com/cloudformation-cli/latest/hooks-userguide/aws-managed-proactive-controls.html)

## 시험 관점

변경 세트는 배포 대상의 변경 내용을 미리 보여주고, 관리형 사전 제어는 변경 전 검사와 경고 또는 차단을 담당한다. 리소스 보존이 목적이라면 스택에서 제거할 때 적용하는 `DeletionPolicy`와 업데이트 중 교체할 때 적용하는 `UpdateReplacePolicy`를 구분한다. [CloudFormation 데이터 보호 및 업무 연속성 제어](https://docs.aws.amazon.com/cloudformation-cli/latest/hooks-userguide/aws-managed-proactive-controls.html)

## 같이 보면 좋은 학습 포인트

- 검증 계정에서 동일한 변경 세트를 바탕으로 `WARN`과 `FAIL`의 결과를 비교한다.
- StackSets로 계정과 리전별 제어 설정을 관리하는 방법을 살펴본다. [AWS 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/11/cloudformation-cdk-proactive-controls/)

## 한 줄 정리

CloudFormation과 CDK의 새 사전 제어로 배포 전에 사용 중인 리소스의 삭제 위험을 확인하고, 설정에 따라 경고하거나 변경을 차단할 수 있다.
