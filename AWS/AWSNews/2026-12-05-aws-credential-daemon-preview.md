# AWS Credential Daemon 공개 및 AWS CLI 연동 프리뷰

- 정리일 2026-12-05
- 발표일 2026-12-04
- [AWS Security Blog 공식 발표](https://aws.amazon.com/blogs/security/introducing-aws-credential-daemon/)

## 핵심 내용

AWS가 로컬 개발 머신의 자격 증명을 보관하는 백그라운드 서비스 AWS Credential Daemon(`credsd`)을 오픈소스로 공개했다. AWS CLI 연동은 macOS와 Linux에서 프리뷰로 제공된다. 데몬은 로그인 세션이나 장기 액세스 키를 암호화해 보관하고, CLI가 요청하면 단기 자격 증명을 제공한다. 기본 키 보호 방식은 macOS의 Data Protection Keychain과 Linux의 TPM 2.0이다.

## 왜 중요한가

개발 머신의 평문 파일에 장기 키나 로그인 세션이 있으면 파일을 읽을 수 있는 프로세스에 그 자격 증명이 노출될 수 있다. 장기 비밀을 데몬에 맡기면 로컬 파일 복사로 재사용 가능한 비밀이 유출될 위험을 줄일 수 있다.

## 서비스·아키텍처 관점

CLI 프로필은 데몬에서 사용할 자격 증명의 이름과 저장 방식을 가리킨다. 데몬은 저장된 세션을 갱신하고 요청 시 임시 자격 증명을 전달한다. 프리뷰에서 로컬 SDK 앱이나 도구를 연결할 때는 해당 도구가 `credential_process` 프로필을 사용할 수 있는지 확인한다. [AWS 공식 발표의 CLI·SDK 안내](https://aws.amazon.com/blogs/security/introducing-aws-credential-daemon/)

## 보안 관점

데몬의 로컬 로그에는 요청 프로세스의 사용자 ID, 프로세스 ID, 실행 파일 경로가 기록된다. AWS API 호출을 CloudTrail에서 개발자와 에이전트별로 구분하려면 에이전트에 전용 IAM 역할을 부여한다. 역할에는 필요한 API 권한만 부여하고, 기존 장기 키의 복사본이 있을 수 있는 환경에서는 이전 후 키 교체도 검토한다. [AWS 공식 발표의 운영 고려 사항](https://aws.amazon.com/blogs/security/introducing-aws-credential-daemon/)

## 운영 관점

- 검증용 프로필로 로그인과 자동 세션 갱신, SDK 앱의 자격 증명 조회를 점검한다.
- 기존 자격 증명 파일과 셸 설정에 평문 키가 남아 있는지 확인한다.
- 초기 프리뷰에서 지원하는 로그인 흐름을 확인한다. 공식 발표에서 `aws login`을 지원하며, `aws sso login` 연동은 추후 제공으로 안내했다. [AWS 공식 발표](https://aws.amazon.com/blogs/security/introducing-aws-credential-daemon/)

## 시험 관점

IAM 정책은 AWS 리소스에 허용되는 작업을 정하고, AWS STS는 임시 자격 증명을 제공한다. Credential Daemon은 워크스테이션에서 장기 비밀과 로그인 세션의 보관을 맡는다. 로컬 자격 증명 요청을 기록하는 데몬 로그와 AWS API 호출을 추적하는 CloudTrail의 역할을 구분해 기억한다.

## 같이 보면 좋은 학습 포인트

- 장기 IAM 액세스 키와 STS 임시 자격 증명의 수명, 회전, 폐기 방법을 비교한다.
- CLI와 SDK가 프로필, 환경 변수, `credential_process`에서 자격 증명을 찾는 순서를 확인한다.

## 한 줄 정리

AWS Credential Daemon은 개발 머신에서 장기 자격 증명을 암호화해 보관하고 CLI와 호환 도구에 단기 자격 증명을 제공한다.
