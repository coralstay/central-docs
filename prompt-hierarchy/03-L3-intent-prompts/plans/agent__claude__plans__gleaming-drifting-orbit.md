# 실배포 결정 확정 + Terraform 얼개 + Infracost + SonarQube (2026-10-29)

## Context
유저가 실배포 방향을 지금 확정하고, Terraform 얼개를 미리 잡아 두기로 했다. 함께 비용 측정(Infracost)과 코드 품질(SonarQube·SonarQube for IDE)을 로컬과 CI 양쪽에서 쓰기로 했다. 실제 AWS apply는 여전히 맨 마지막(TASK-52)이고, 이번 작업에서도 하지 않는다.

유저 결정(2026-10-29)
1. 관리형 미사용: 인프라는 직접 운영한다.
   - 직접 운영: DB·Kafka(k3s 안), 오브젝트 스토리지(MinIO, S3 대신), 이미지 레지스트리(GHCR), 모니터링(Prometheus·Alertmanager, CloudWatch 대신), TLS(cert-manager), CloudFront 없음
   - 유지: 기능 제공자인 Cognito·SMS, 접속·비밀 값용 SSM(무료)
2. 도메인: 나중에 정한다. 그때까지는 EIP에 sslip.io 이름을 붙여 Let's Encrypt를 쓰는 안을 TASK-52에 미결로 적는다.
3. 비용 절감: 아래 조사 결과대로 스팟 노드 1대에 LB를 두지 않는다(유저 선택).
4. WAF: TASK-52 때 자세히 본다. CloudFront를 없애면 AWS WAF를 붙일 곳이 없다는 점을 미결로 적는다.
5. Infracost: 로컬(`make cost`)과 CI에서 쓴다. 무료 API 키를 쓰고, 가격 조회 때 리소스 메타데이터만 전송된다.
6. SonarQube Community Build: VM 안에서 단독 모드로 띄우고, IDE는 SonarQube for IDE(옛 SonarLint) 연결 모드로 붙인다. CI에도 넣는다.

## 비용 조사 결과 (us-east-1, 월 730시간)
| 항목 | 값 |
|---|---|
| t4g.large(8GB) 온디맨드 | $0.0672/h ≈ $49 |
| t4g.large 스팟 | 약 $0.021~0.026/h ≈ $15~19 (온디맨드 대비 약 58% 절감) |
| t4g.medium(4GB) 스팟 | ≈ $12. 플랫폼 전체를 띄우기에는 부족 |
| 공인 IPv4 | $0.005/h ≈ $3.65/개 → EIP 1개만 쓴다 |
| EBS gp3 | 루트 20GB + 데이터 20GB ≈ $3.2 |
| 스냅샷 | 증분 백업 ≈ $1 |
| t4g.small 무료 체험 | 2026-12-31까지. 2GB라 노드로는 부족하고, 나중에 HAProxy LB를 켤 때만 쓸모 있음 |
| 신규 계정 크레딧 | 최대 $200(가입 6개월). 계정 상태에 따라 다름 |

추정 합계: 상시 가동 시 약 $22~27/월. 밤 12시간 정지하면 약 $15/월. 지금 레거시 계획(t4g.small 2GB와 CloudFront, 약 $20~21)과 비슷한 비용으로 메모리가 4배가 된다. NAT·ALB·CloudWatch·RDS·MSK는 쓰지 않는다. Savings Plan은 1년 약정이라 이 프로젝트에는 맞지 않는다.

## 작업 1: backlog 정리 (승인되면 바로, 커밋 1개)
- **새 결정 기록 decision-11** "실배포 인프라: 관리형 미사용 · 스팟 1대 · LB·CloudFront 없음": 위 1~4와 비용 표를 적는다.
  - decision-1(EC2+Compose)·3(CloudFront 단일 오리진)·10(static export)은 AWS 단계에서 대체된다고 표시한다.
  - decision 상태를 바꾸는 CLI가 없으면 decision-11 본문과 doc-4에만 적는다.
- **doc-4**: "관리형 범위" 행을 확정 내용으로 바꾸고 변경 이력에 추가한다.
- **TASK-52 AC 수정**
  - #1: HAProxy LB EC2 대신 스팟 노드 1대에 Traefik을 바로 노출한다. HAProxy 모듈은 만들되 기본으로 꺼 둔다.
  - #2: GHCR, MinIO(S3 대신), CloudFront 없음. Cognito·SMS·SSM은 유지한다.
  - #3: CloudWatch 대신 Prometheus·Alertmanager.
  - 미결 AC 추가: 도메인(sslip.io 임시안), WAF 위치(CloudFront가 없으면 붙일 곳이 없음).
- **AWS draft-17~22 매핑(유저가 승인함)**: 로컬에서 가능한 항목은 TASK-40·42·60·61·62에 AC로 붙이고, AWS에서만 되는 항목은 TASK-52로 보낸다.
  - EC2+Compose 레거시 항목은 폐기한다.
  - 관리형을 쓰지 않으면서 의미가 없어진 OPS-6(ECR)·OPS-7·8(CloudFront)·OPS-35(SNS·CloudWatch)도 폐기한다.
  - 폐기 사유는 draft 노트에 남기고 `backlog draft archive`로 보관한다.
- **새 draft 3개** 작성 → 유저 확인 후 승격(아래 작업 2~4)
  - 의존: 65·67은 64 다음, 66은 65 다음, 52는 65 다음
  - 실행 순서: 64 → 65 → 66 → 67 → 36 → …

## 작업 2: TASK-65 [AWS] 플랫폼 Terraform 얼개 (`infra/platform/`, apply 없음)
레거시 `infra/main`은 TASK-52 AC #5(철거)까지 손대지 않고, 새 루트 스택을 만든다.
- `infra/platform/{versions,providers,variables,main,outputs}.tf`. backend는 기존 bootstrap의 S3 state를 재사용하고, 키만 분리한다.
- **network**: `infra/main/modules/network`를 상대 경로로 재사용한다(public subnet 1개, NAT 없음).
- **modules/k3s_node**
  - 이미지: Rocky 9.8 arm64 AMI 조회(owner 792107900819, 이름 필터)
  - 인스턴스: `aws_instance`에 `instance_market_options`(스팟, persistent, 회수 시 stop), 기본 t4g.large
  - 보안: IMDSv2 필수, EBS 암호화
  - 데이터 볼륨: gp3를 따로 두고 attach(Postgres·MinIO·local-path용)
  - 네트워크: EIP 1개. SG는 80·443만 열고(IPv4·IPv6), 22는 열지 않는다.
  - IAM: SSM Core와 `/board/*` 파라미터 읽기 권한(External Secrets용)
  - user_data: cloud-init에서 `deploy/rocky/install.sh --profile server`를 실행한다. k3s 설치는 TASK-36의 스크립트를 쓰므로 자리만 둔다.
- **modules/lb_node**(HAProxy): `enable_lb_node=false`가 기본이고 얼개만 만든다.
- **스냅샷·예산**: 데이터 볼륨 스냅샷은 `enable_snapshots` 토글. AWS Budgets 알림(무료 2개)은 `budget_monthly_usd`와 이메일 변수로 만든다.
- **기존 모듈 재사용**: `cognito`, 필요하면 `ci_oidc`.
- **`tests/platform.tftest.hcl`**: mock_provider로 오프라인에서 돈다. `scripts/test.sh`가 tests 디렉터리를 자동으로 찾으므로 별도 연결이 필요 없다. 검증 항목:
  - 스팟 설정, 22번 포트 미개방, IMDSv2, 암호화
  - EIP 1개, NAT·LB·CloudFront 리소스 없음
  - lb_node를 켜면 생성됨
- README에 AWS 실배포 설계 절과 비용 표를 추가한다.

## 작업 3: TASK-66 [비용] Infracost 로컬·CI
- 버전을 고정해 설치한다: VM은 `deploy/rocky/install.sh` dev 프로필의 고정 버전 목록에, CI는 체크섬 검증 다운로드로.
- `infracost.yml`(대상: infra/platform, 비교용 infra/main)과 `infracost-usage.yml`(가동 시간, 스냅샷 크기 등).
  - Infracost가 스팟 가격을 계산하지 못하면 usage 파일이나 문서로 보정한다. 실제로 계산되는지 확인하는 것을 AC로 둔다.
- `make cost`(VM에서 실행, 기존 `vm_proxy_if_mac` 재사용)와 `make cost-diff`(main 대비).
  - API 키가 없으면 경고하고 건너뛴다. terraform이 없을 때와 같은 방식이다.
  - 키 등록은 유저가 VM에서 `infracost configure set api_key`로 직접 한다. `.env`·Bash에 키를 쓰지 않는다.
- **비용 상한 검사** `scripts/cost-guard.sh`: breakdown JSON의 `totalMonthlyCost`가 상한(기본 $30)보다 크면 실패한다. 샘플 JSON으로 셸 테스트를 고정하므로 make test 안에서 오프라인으로 돈다.
- **CI**: infra 변경 PR에서 breakdown·diff를 PR 코멘트로 달고 cost-guard를 돌린다. 키는 GitHub secret `INFRACOST_API_KEY`(유저가 등록).

## 작업 4: TASK-67 [품질] SonarQube·SonarQube for IDE 로컬·CI
- **서버 실행**: `deploy/sonar/compose.yaml`(SonarQube Community Build 다이제스트 고정 + postgres:18-alpine)을 VM Podman으로 띄운다.
  - `make sonar-up`·`sonar-down`·`sonar-status`·`sonar-scan`. 접속은 `http://<VM IP>:9000`(VM IP 방식 결정과 같음).
- **메모리**: 공식 최소가 4GB라 단독 모드로만 띄운다.
  - k3s가 떠 있거나 make test 잠금이 잡혀 있으면 실패한다. `scripts/_vm.sh`의 사전 검사와 잠금을 재사용한다.
  - `deploy/k8s/budgets.txt`에 `sonar` 예산을 추가하고, 힙은 `SONAR_*_JAVAOPTS`로 줄인다.
- **install.sh dev 프로필**: sysctl `vm.max_map_count=524288`, `fs.file-max=131072`, nofile 131072.
- **분석 대상**
  - 백엔드: Gradle `org.sonarqube` 플러그인 + JaCoCo XML
  - 프론트: vitest 커버리지 lcov + sonar-scanner-cli 컨테이너(다이제스트 고정)
  - `sonar.qualitygate.wait=true`로 게이트에 걸리면 make가 실패한다. 게이트는 새 코드 기준이라 기존 부채로는 막히지 않는다. 첫 분석 결과(기준선)는 노트에 기록한다.
- **토큰**: 유저가 UI에서 만들어 VM 설정 파일에 둔다. Bash나 `.env`에는 쓰지 않는다.
- **IDE**: `.sonarlint/connectedMode.json`을 커밋하고, README에 VS Code·IntelliJ 연결 모드 안내를 쓴다.
- **CI**: `sonar.yml`에서 GHA 서비스 컨테이너로 SonarQube를 띄워 분석하고 게이트를 확인한다. 관리자 비밀번호는 실행할 때마다 API로 바꾼다.

## 진행 방식 (공통)
- 승인되면 작업 1을 반영하고 draft 3개를 만든다. 유저가 draft를 확인하면 승격하고, 관련 의사결정(`--add-ref decision-11`)과 문서(`--doc doc-4`)를 연결한다.
- 실행은 태스크마다 다음 순서다.
  1. `task view` → In Progress → `task/<ID>` 브랜치
  2. 서브에이전트가 AC마다 테스트(`<ID>#n`·`<ID>#Bk` 표식) → 구현 → 커밋
  3. 부모가 make test로 다시 검증
  4. 독립 서브에이전트가 리뷰하고 반영
  5. Done
- 실제 AWS 호출과 apply는 하지 않는다.
- 선행 조건: TASK-64를 마무리해야 한다(유저가 UTM 공유 디렉터리를 붙인 뒤). VM이 꺼져 있으면 커밋 훅의 make test가 실패하므로, backlog 커밋도 VM을 켠 뒤에 한다.

## 검증
- 작업 1: `backlog task view TASK-52/40/42/60~62 --plain`에서 AC가 바뀐 것을 확인하고, `backlog draft list`에서 보관 처리를 확인한다.
- 작업 2: `make test`(terraform fmt·validate·test)를 통과한다. `terraform -chdir=infra/platform plan`은 자격 증명이 없어 하지 않는다.
- 작업 3: `make cost`가 키가 없으면 SKIP, 키가 있으면 월 비용 표를 출력하는지 본다. cost-guard 셸 테스트가 통과해야 하고, CI에서는 PR 코멘트를 확인한다.
- 작업 4: VM에서 `make sonar-up` → `make sonar-scan`이 게이트 결과를 출력하는지 본다. k3s가 떠 있을 때 거부되는지 셸 테스트로 확인한다. CI sonar job도 통과해야 한다.

## 출처
- t4g 가격: https://calculator.holori.com/aws/ec2/t4g.large/us-east-1 , https://calculator.holori.com/aws/ec2/t4g.medium/us-east-1
- IPv4 요금: https://aws.amazon.com/blogs/networking-and-content-delivery/identify-and-optimize-public-ipv4-address-usage-on-aws
- t4g.small 무료 체험 연장: https://dev.classmethod.jp/en/articles/ec2-t4g-small-free-tier-2026/
- 신규 계정 크레딧: https://aws.amazon.com/about-aws/whats-new/2025/07/aws-free-tier-credits-month-free-plan/
- Infracost 자체 호스팅: https://community-chat.infracost.io/t/13272999/hello-i-have-self-hosted-the-cloud-pricing-api-we-have-a-bot
- SonarQube 요구 사항: https://docs.sonarsource.com/sonarqube-community-build/server-installation/server-host-requirements , 연결 모드: https://docs.sonarsource.com/sonarqube-community-build/user-guide/connected-mode.md
