# AWS Interconnect - last mile, Megaport 연동 정식 출시

- 정리일 2026-12-06
- 발표일 2026-12-04
- [AWS What's New 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/interconnect-last-mile-ga-megaport/)

## 핵심 내용

AWS Interconnect - last mile의 Megaport 연동이 정식 출시됐다. 데이터센터, 지사, 코로케이션 시설을 Megaport 네트워크를 통해 AWS에 사설로 연결할 수 있다. Megaport는 31개국의 1,200개 이상 데이터센터에서 연결을 지원한다고 AWS는 설명한다. AWS 측 연결을 제공하는 도시권은 산호세와 버지니아 북부다.

연결은 기본적으로 물리적으로 분리된 두 위치에 네 개의 이중화 링크로 구성된다. AWS 관리 콘솔에서 대역폭을 1Gbps부터 100Gbps까지 조정할 수 있으며, 발표된 99.99% 가용성 SLA는 Direct Connect 포트까지 적용된다. [AWS 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/interconnect-last-mile-ga-megaport/)

## 왜 중요한가

여러 오피스에서 AWS로 데이터를 보내는 팀은 회선 개통과 라우터 구성에 드는 작업을 줄이고, 사용량이 늘 때 대역폭을 조정할 수 있다. 기본 링크 이중화는 개별 링크 장애에 대비하는 데 도움이 된다.

## 서비스·아키텍처 관점

연결은 사내 네트워크에서 Megaport를 거쳐 AWS Direct Connect 포트로 이어진다. 설계 시 시설에서 Megaport까지의 경로, AWS 측 연결 도시권, 연결 대상 VPC까지의 라우팅을 확인한다. 지사 장비와 애플리케이션을 포함한 전체 경로의 복구 목표는 서비스 SLA의 적용 범위를 바탕으로 별도 검증한다.

## 보안 관점

AWS와 파트너의 에지 장비 사이 트래픽에는 기본적으로 MACsec이 적용된다. 암호화 요건을 검토할 때는 이 구간과 사내 장비에서 애플리케이션까지의 전체 경로를 구분한다. 애플리케이션에 종단 간 암호화가 필요하면 TLS 적용 범위도 확인한다. [AWS 공식 발표](https://aws.amazon.com/about-aws/whats-new/2026/12/interconnect-last-mile-ga-megaport/)

## 운영 관점

- 시설의 Megaport 접속 가능 여부와 AWS 측 연결 도시권을 확인한다.
- 링크 장애를 모의해 연결 복구 시간과 남은 경로의 처리량을 측정한다.
- 대역폭을 조정하기 전에 피크 시간대 처리량을 확인하고, 변경 후 지연과 패킷 손실을 비교한다.

## 시험 관점

하이브리드 네트워크 문제에서는 사설 연결, 물리 경로 이중화, 암호화 적용 구간을 각각 확인한다. 가용성 수치를 비교할 때는 SLA의 측정 지점과 업무가 의존하는 전체 경로를 확인한다.

## 같이 보면 좋은 학습 포인트

- 링크 장애와 시설 장애가 각각 어떤 경로에 영향을 주는지 그려 본다.
- Direct Connect의 가용성 설계에서 고객 장비와 AWS 측 연결 위치가 어떤 역할을 하는지 살펴본다. [AWS Direct Connect 복원력 권장 사항](https://aws.amazon.com/directconnect/resiliency-recommendation/)

## 한 줄 정리

Megaport 연동이 정식 출시되면서 Megaport 접속 시설에서 AWS로 대역폭을 조정할 수 있는 이중화 사설 연결을 구성할 수 있다.
