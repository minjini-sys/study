# AWS Organizations, 계정 초대 수락에 일회용 코드 검증 추가

- 정리일 2026-12-09
- 발표일 2026-12-08
- [AWS What's New 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-orgs-one-time-passcode-verification/)

## 핵심 내용

AWS Organizations가 계정 초대 수락에 일회용 코드(OTP) 검증을 추가했다. 검증 대상인 초대는 초대받은 계정의 기본 이메일 주소로 받은 코드를 AWS 관리 콘솔 또는 `AcceptHandshake` API에 제출해야 수락할 수 있다. 발표 기준 제공 리전은 미국 동부(버지니아 북부)다. [AWS 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/aws-orgs-one-time-passcode-verification/)

## 왜 중요한가

계정이 새 조직에 가입하면 해당 조직의 관리와 통합 결제 범위에 들어간다. 수락 권한이 위임된 계정에서 OTP 검증이 요구되면, 이동을 완료하려면 계정 기본 메일함에 접근할 수 있는 담당자의 확인도 필요하다. 조직 간 계정 마이그레이션에서 계정 소유자의 확인 절차를 마련할 수 있다.

## 서비스·아키텍처 관점

초대하는 조직의 관리 계정이 초대를 보낸다. 초대받은 계정에서 초대를 검토하고, AWS가 검증을 요구하면 기본 메일함의 OTP로 수락을 완료한다. API 기반 마이그레이션은 검증이 필요한 경우 승인 담당자로부터 코드를 안전하게 전달받아 `AcceptHandshake`의 `OneTimePasscode` 매개변수에 제공하는 흐름을 고려한다. [초대 전송 안내](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_invite-account.html) · [OTP 문제 해결](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_troubleshoot.html)

## 보안 관점

`organizations:AcceptHandshake` 권한을 계정 이동 담당 역할에 한정하고, 기본 메일함 접근 권한도 정기적으로 점검한다. OTP 값은 배포 로그나 티켓에 기록하지 않는다. 조직 초대에 응답하기 전에 초대 조직의 ID와 내부에서 승인한 이동 대상이 일치하는지 확인한다.

## 운영 관점

- 마이그레이션 전에 초대받을 계정의 기본 이메일 주소와 담당자를 확인한다.
- OTP는 15분간 유효하다. 재발송하면 이전 코드는 무효가 되므로 가장 최근에 받은 코드를 사용한다. [AWS Organizations 문제 해결 문서](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_troubleshoot.html)
- 수락 후 계정이 의도한 조직과 조직 단위(OU)에 배치됐는지 확인하고, 적용된 서비스 제어 정책(SCP)을 검토한다.

## 시험 관점

AWS Organizations의 관리 계정은 초대를 보내고, 초대받은 계정의 권한 있는 주체가 수락한다. IAM 정책은 API 작업을 수행할 수 있는지 제어하고, OTP는 검증 대상 초대에서 기본 메일함 접근을 확인한다.

## 같이 보면 좋은 학습 포인트

- 초대 발송, 수락, 만료에 따른 상태 변화를 확인한다.
- 기존 계정을 조직으로 가져오는 경우와 조직 안에서 계정을 새로 만드는 경우의 관리 절차를 비교한다. [AWS Organizations 계정 초대 안내](https://docs.aws.amazon.com/organizations/latest/userguide/orgs_manage_accounts_invite-account.html)

## 한 줄 정리

AWS Organizations는 검증이 필요한 계정 초대에 기본 이메일로 받은 일회용 코드를 요구해 승인되지 않은 조직 이동을 방지한다.
