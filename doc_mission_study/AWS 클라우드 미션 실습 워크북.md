# AWS 클라우드 미션 실습 워크북

Dec 10, 2026 · @안흥

서울 리전에 VPC, 서브넷, EC2(Nginx)를 직접 만들어 외부에 공개하고 증빙 4종을 제출한 뒤 전부 삭제하는 미션을, 단계별 따라하기와 스크린샷 지점, 확인 방법과 함께 정리했습니다.

## 이 워크북 사용법

이 문서는 개념 학습서와 짝을 이루는 **손으로 따라 하는 실습서**입니다. 개념은 앞에서 읽은 학습서를 기준으로 하고, 여기서는 "무엇을 누르고, 무엇을 확인하고, 어디서 스크린샷을 찍고, 왜 그렇게 하는지"만 다룹니다. Step 번호 순서대로 한 번에 하나씩 진행하세요.

각 Step은 같은 틀로 되어 있습니다.

| 칸 | 의미 |
| --- | --- |
| 목표 | 이 Step이 끝나면 무엇이 만들어져 있어야 하는가 |
| 왜 하는가 | 미션의 어떤 요구사항·개념과 연결되는가 |
| 따라하기 | 콘솔 클릭과 명령어, 순서대로 |
| 📸 스크린샷 | 이 시점에 반드시 찍을 화면과 파일명 |
| ✅ 확인 | 정상 결과가 무엇인지 (이게 아니면 다음으로 넘어가지 않기) |
| 막히면 | 자주 나는 오류와 첫 번째로 볼 곳 |
| 설명 연습 | 동료 평가에서 받을 질문을 미리 말로 답해 보기 |

**콘솔 화면 문구에 대하여.** AWS 콘솔은 자주 바뀌어서 버튼 이름이 조금 다를 수 있습니다. 이름이 다르면 같은 뜻의 항목을 찾으세요. 이 문서는 한국어 콘솔 기준 이름 뒤에 영문 이름을 함께 적었습니다. 영문 콘솔로 바꿔 두면 검색과 오류 해석이 더 쉽습니다.

**지켜야 할 작업 습관 5가지**

1. 만드는 모든 리소스의 **VPC 칸이 `codyssey-vpc`** 인지 매번 확인합니다. 기본 VPC로 되어 있는 실수가 제일 흔합니다.
2. 콘솔 오른쪽 위 리전이 **아시아 태평양(서울) ap-northeast-2** 인지 수시로 봅니다.
3. 만드는 리소스마다 태그 `Project = codyssey-aws` 를 답니다. 정리할 때 빠뜨림을 막아 줍니다.
4. 스크린샷은 지금 찍습니다. 삭제하고 나면 다시 찍을 수 없습니다.
5. 한 번에 하나만 바꾸고, 바꾸기 전 값을 메모합니다. 트러블슈팅 보고서의 재료가 됩니다.

### 작업 폴더와 스크린샷 파일명

스크린샷에는 번호를 붙여 파일명을 미리 정해 두면 README와 보고서에 넣을 때 편합니다. 저장 위치는 저장소의 `docs/images/` 입니다. 계정 ID, 이메일, 비밀번호가 보이면 가린 뒤 저장합니다.

| 파일명 | 담아야 할 화면 | 쓰이는 곳 |
| --- | --- | --- |
| `01-iam-user-policy.png` | IAM 사용자에 붙은 정책 목록(AdministratorAccess 없음) | README 보안 요약 |
| `02-vpc.png` | VPC 목록의 codyssey-vpc (Available, 10.0.0.0/16) | 다이어그램 자료 |
| `03-subnet.png` | 서브넷 상세 (10.0.1.0/24, ap-northeast-2a) | 다이어그램 자료 |
| `04-igw-attached.png` | IGW 상태 Attached와 연결된 VPC | 다이어그램 자료 |
| `05-route-table.png` | 라우트 탭 (0.0.0.0/0 → igw) + 서브넷 연결 탭 | README, 다이어그램 |
| `06-sg-inbound.png` | 보안 그룹 인바운드 규칙 (80, 22만) | README, 필수 요건 근거 |
| `07-ec2-running.png` | 인스턴스 running, 2/2 통과, 퍼블릭 IPv4 | README |
| `08-ssh-outbound.png` | SSH 접속 화면에서 `curl -sI https://example.com` 200 | README (아웃바운드 근거) |
| `09-localhost-200.png` | EC2 안에서 `curl -I http://localhost` 200 | README (필수 요건 근거) |
| `10-external-access.png` | 내 PC에서 외부 접속 성공 (주소창/명령에 퍼블릭 IP) | **제출 필수 증빙** |
| `11-nginx-access-log.png` | access.log에 내 공인 IP의 요청 기록 | 보강 증거 (선택) |
| `12-iam-s3-denied.png` | IAM 사용자로 S3 콘솔 접근 거부 | 최소권한 증명 |
| `13-ts1-before.png` / `14-ts1-after.png` | 트러블슈팅 1: 오류 화면 / 해결 후 화면 | 트러블슈팅 보고서 |
| `15-ts2-before.png` / `16-ts2-after.png` | 트러블슈팅 2 (같은 방식) | 트러블슈팅 보고서 |
| `17-cleanup-ec2.png` \~ `21-cleanup-vpc.png` | 정리 후 EC2, 볼륨, 탄력적 IP, IGW, VPC 목록 | 정리 체크리스트 |

한 번 더 강조합니다. **10번 외부 접속 스크린샷이 제출의 핵심**이고, 이 화면의 IP와 07번의 퍼블릭 IPv4가 같아야 합니다. 그래서 증빙을 찍는 동안에는 인스턴스를 Stop/Start 하지 않습니다(퍼블릭 IP가 바뀝니다).

## 미션 요구사항 ↔ Step ↔ 증빙 대응표

미션 문서의 요구사항을 한 줄씩 쪼개 어느 Step에서 충족하고 무엇으로 증명하는지 연결했습니다. 마지막에 이 표로 제출 전 점검을 합니다.

| 미션 요구사항 | 충족 방법 | Step | 증빙 |
| --- | --- | --- | --- |
| VPC 1개 생성 | `codyssey-vpc` 10.0.0.0/16 | 2 | 02 |
| Public Subnet 1개 | `codyssey-public-subnet` 10.0.1.0/24 | 3 | 03 |
| IGW를 VPC에 연결 | `codyssey-igw` Attach | 4 | 04 |
| Route Table에 0.0.0.0/0 → IGW | `codyssey-public-rt` + 서브넷 명시 연결 | 5 | 05 |
| 인스턴스에서 인터넷 아웃바운드 (`curl https://example.com`) | SSH 접속 후 실행 | 9 | 08 |
| Public Subnet에 EC2 1대 | t3.micro, Ubuntu LTS, 8GiB | 8 | 07 |
| SSH 접속 | 키 페어 + 22번(내 IP) | 6, 7, 9 | 08 |
| 웹 서버(Nginx) 설치·실행 | `apt install nginx`, `systemctl` | 10 | 09 |
| `curl http://localhost` 200 | EC2 안에서 실행 | 10 | 09 |
| SG 인바운드는 필요한 포트만 | 80, 22 두 줄만 | 6 | 06 |
| 80은 0.0.0.0/0 허용 | HTTP 규칙 | 6 | 06 |
| 22는 내 IP에서만 | SSH 규칙, 소스 `내IP/32` | 6 | 06 |
| 0.0.0.0/0 전체 포트 허용 금지 | 규칙 두 줄 외에 만들지 않음 | 6 | 06 |
| IAM 사용자 1개, EC2/VPC/SG 범위 권한 | 사용자 정의 정책 | 1 | 01 |
| 무관한 서비스(S3/RDS) 권한 없음, Admin 금지 | S3 접근 거부 확인 | 1, 13 | 01, 12 |
| 외부 접속 검증 A 또는 B, README에 명시 | `/health` 또는 브라우저 | 11, 15 | 10, README |
| 모든 리소스 서울 리전 | 콘솔 리전 표시 확인 | 전 단계 | 스크린샷 우상단 |
| 루트 계정 미사용 | IAM 사용자로만 실습 (Step 1 참고) | 1 이후 전부 | README |
| 프리티어 범위, micro 인스턴스 | t3.micro, "프리 티어 사용 가능" 표시 | 0, 8 | 07 |
| EBS 8\~10GiB | 기본 8GiB 유지 | 8 | 07 |
| 키 페어 1개 | `codyssey-key` | 7 | — |
| 아키텍처 다이어그램 1장 | draw.io 로 작성 | 15 | `docs/architecture.png` |
| 트러블슈팅 보고서 최소 1건 (6항목) | 의도적 장애 2건 | 14, 15 | `docs/troubleshooting.md` |
| 정리: EC2, EBS, EIP, IGW, VPC | 역순 삭제 후 목록 0건 확인 | 16 | 17\~21, `docs/cleanup-checklist.md` |
| (권장) Billing 확인 | 정리 다음 날 확인 | 16 | 선택 |

**"루트 미사용"에 대한 정직한 메모.** IAM 사용자를 처음 만들려면 어쨌든 한 번은 루트(또는 관리자 권한을 가진 다른 계정)로 로그인해야 합니다. 그래서 루트는 "IAM 사용자 만들기" 한 번에만 쓰고 바로 로그아웃하며, 실습의 모든 리소스 작업은 IAM 사용자로 합니다. README에 이 사실을 한 줄 적어 두면 오해가 없습니다.

## Step 0. 시작 전 준비

**목표.** 과금과 보안 사고를 막는 안전장치를 먼저 깔고, 증빙을 담을 폴더와 내 IP를 준비한다.

**왜 하는가.** 클라우드는 켜 둔 만큼 과금되고, 설정 실수가 곧 보안 사고입니다. 미션의 "프리티어 범위", "루트 미사용", "과금 방지" 요구사항이 모두 여기서 시작됩니다.

### 0-1. 내 계정이 어떤 프리티어인지 확인

1. 루트(또는 관리자)로 콘솔에 로그인합니다. 이 단계와 0-2, 0-3 외에는 루트를 쓰지 않습니다.
2. 검색창에 `Billing and Cost Management` 를 입력해 들어가 Free Tier(프리 티어) 또는 크레딧 메뉴를 엽니다.
3. 아래 셋 중 어디인지 메모합니다.

| 내 계정 | 무료 범위 | 이번 실습에서의 의미 |
| --- | --- | --- |
| 2025년 7월 15일 이후 가입 | 가입 시 $100 크레딧 + 활동으로 최대 $100 추가. Free 플랜은 6개월 또는 크레딧 소진 중 먼저 오는 시점까지 | 크레딧에서 차감되므로 소액이지만, 크레딧이 바닥나면 Free 플랜 계정은 닫힙니다 |
| 2025년 7월 15일 이전 가입 (12개월 이내) | 12개월 무료. t2.micro/t3.micro 월 750시간 | 인스턴스 1대는 범위 안 |
| 프리티어 없음 (12개월 경과 등) | 없음 | 요금이 그대로 나옵니다. 하루 안에 끝내고 곧바로 삭제하세요. 요금은 EC2 가격 페이지에서 t3.micro 서울 리전 시간당 가격을 확인합니다 |

정책은 바뀔 수 있으니 [AWS Free Tier 공식 FAQ](https://aws.amazon.com/free/free-tier-faqs/)가 최종 기준입니다. 공인 IPv4 주소는 사용 중이든 아니든 시간당 $0.005가 청구되며, 구방식 프리티어의 EC2에는 월 750시간 무료가 따로 있습니다. 이 실습은 EC2에 붙는 공인 IP 1개뿐이라 소액이지만, 그래서 더더욱 마지막 삭제 확인이 중요합니다.

**스크린샷.** 필수는 아니지만 Free Tier/크레딧 화면을 한 장 찍어 두면 "프리티어 범위" 요구사항 근거가 됩니다. 파일명 `00-account-plan.png`, 계정 ID와 이메일은 가립니다.

### 0-2. 루트 MFA 켜기

1. 콘솔 우측 상단 계정 이름을 눌러 `보안 자격 증명(Security credentials)` 을 엽니다.
2. `멀티 팩터 인증(MFA)` 에서 디바이스를 할당합니다. 인증 앱(Google Authenticator 등)을 고르면 가장 간단합니다.
3. QR을 스캔하고 연속된 코드 2개를 입력합니다.

**확인.** MFA 항목에 디바이스가 등록되어 있으면 됩니다.

### 0-3. 예산 알림 만들기

1. `Billing and Cost Management` → `Budgets(예산)` → `예산 생성`.
2. 템플릿은 `제로 지출 예산(Zero spend budget)` 또는 월 $1 짜리 `월별 비용 예산` 중 하나를 고르고, 알림 받을 이메일을 입력합니다.
3. 생성 후 목록에 보이면 끝입니다. 메뉴 이름이 다르면 `Budgets` 로 검색하세요.

**왜.** 실수로 켜 둔 리소스를 요금 청구서보다 먼저 알려 주는 유일한 자동 장치입니다.

### 0-4. 작업 폴더와 `.gitignore`

제출물은 저장소의 정해진 위치에 있어야 하므로 처음부터 구조를 만듭니다.

Windows PowerShell:

```powershell
mkdir codyssey-aws-web
cd codyssey-aws-web
mkdir docs
mkdir docs/images
git init
```

Mac/Linux 터미널:

```bash
mkdir -p codyssey-aws-web/docs/images
cd codyssey-aws-web
git init
```

`.gitignore` 파일을 만들어 아래 두 줄을 넣습니다. 키 파일을 실수로 올리는 사고를 막는 장치입니다.

```text
*.pem
*.key
```

키 파일(`.pem`)은 이 폴더가 아니라 `C:\Users\내이름\.ssh\` (Mac/Linux는 `~/.ssh/`) 같은 저장소 밖에 둡니다.

### 0-5. 내 공인 IP 확인과 기록

```powershell
curl.exe https://checkip.amazonaws.com
```

(Mac/Linux는 `curl https://checkip.amazonaws.com`.) 나온 숫자 4덩어리가 지금 인터넷에서 보이는 내 주소입니다. 메모장에 적어 두세요. 나중에 SSH가 `timed out` 일 때 가장 먼저 비교할 값입니다.

주의할 점 세 가지입니다. 집 인터넷의 공인 IP는 공유기 재부팅이나 시간 경과로 바뀔 수 있고, 와이파이에서 휴대폰 핫스팟으로 바꾸면 다른 IP가 되며, VPN이 켜져 있으면 VPN 서버의 IP가 나옵니다. 실습 중에는 VPN을 끄고 같은 네트워크에서 작업하세요.

### 0-6. 스크린샷 단축키

Windows `Win + Shift + S`, Mac `Cmd + Shift + 4`. 찍은 뒤 `docs/images/` 에 위 표의 파일명으로 저장하는 습관을 들이세요.

**Step 0 확인 목록**

- [ ] 내 계정이 위 세 유형 중 무엇인지 안다
- [ ] 루트에 MFA가 켜져 있다
- [ ] Budgets 알림이 만들어졌다
- [ ] `docs/images` 폴더와 `.gitignore`(`*.pem`) 가 있다
- [ ] 내 공인 IP를 메모했다

**설명 연습.** "왜 루트로 작업하지 않나요?" → 루트는 계정의 모든 권한을 가져서 유출·실수 시 피해가 가장 크기 때문에, 필요한 권한만 가진 IAM 사용자로 일합니다.

## Step 1. IAM 사용자와 최소 권한 정책

**목표.** 실습 전용 IAM 사용자 1개를 만든다. 권한은 EC2/VPC/보안 그룹 작업과 서울 리전으로 좁히고, 관리자 권한과 액세스 키는 만들지 않는다.

**왜 하는가.** 미션의 IAM 요구사항 세 가지(범위 제한, 무관한 서비스 권한 없음, AdministratorAccess 금지)를 이 Step에서 만족시킵니다. 계정이 유출되거나 내가 실수해도 피해가 이 권한 범위 안에서 끝납니다.

### 1-1. 정책(Policy) 만들기

1. 검색창에 `IAM` 을 입력해 IAM 콘솔을 엽니다.
2. 왼쪽 `정책(Policies)` → `정책 생성(Create policy)`.
3. `JSON` 편집기를 선택하고 기존 내용을 지운 뒤 아래를 붙여 넣습니다.

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "ConsoleReadOnly",
      "Effect": "Allow",
      "Action": [
        "ec2:Describe*",
        "ec2:GetSecurityGroupsForVpc",
        "ec2:GetConsoleOutput"
      ],
      "Resource": "*"
    },
    {
      "Sid": "AmiLookupViaPublicParameters",
      "Effect": "Allow",
      "Action": [
        "ssm:GetParameter",
        "ssm:GetParameters"
      ],
      "Resource": "arn:aws:ssm:ap-northeast-2::parameter/aws/service/*"
    },
    {
      "Sid": "BuildAndCleanUpInSeoulOnly",
      "Effect": "Allow",
      "Action": [
        "ec2:CreateVpc", "ec2:DeleteVpc", "ec2:ModifyVpcAttribute",
        "ec2:CreateSubnet", "ec2:DeleteSubnet", "ec2:ModifySubnetAttribute",
        "ec2:CreateInternetGateway", "ec2:DeleteInternetGateway",
        "ec2:AttachInternetGateway", "ec2:DetachInternetGateway",
        "ec2:CreateRouteTable", "ec2:DeleteRouteTable",
        "ec2:CreateRoute", "ec2:DeleteRoute",
        "ec2:AssociateRouteTable", "ec2:DisassociateRouteTable",
        "ec2:CreateSecurityGroup", "ec2:DeleteSecurityGroup",
        "ec2:AuthorizeSecurityGroupIngress", "ec2:RevokeSecurityGroupIngress",
        "ec2:ModifySecurityGroupRules", "ec2:UpdateSecurityGroupRuleDescriptionsIngress",
        "ec2:CreateKeyPair", "ec2:DeleteKeyPair",
        "ec2:RunInstances", "ec2:TerminateInstances",
        "ec2:CreateTags", "ec2:DeleteVolume"
      ],
      "Resource": "*",
      "Condition": {
        "StringEquals": { "aws:RequestedRegion": "ap-northeast-2" }
      }
    }
  ]
}
```

4. `다음` → 정책 이름 `codyssey-ec2-vpc-seoul-only` → `정책 생성`.

**이 정책을 읽는 법 (설명 연습의 재료입니다)**

| 문장 | 하는 일 | 설계 이유 |
| --- | --- | --- |
| ConsoleReadOnly | 목록·상세 조회 | 콘솔은 화면마다 조회 API를 부릅니다. 조회에는 리전 조건을 걸지 않아서, 정리할 때 다른 리전도 눈으로 훑어 볼 수 있습니다 |
| AmiLookupViaPublicParameters | AWS가 공개한 AMI 안내 값(`/aws/service/...`)만 읽기 | 인스턴스 시작 마법사가 최신 AMI를 찾을 때 씁니다. 읽기 전용이고 대상 경로도 좁혔습니다 |
| BuildAndCleanUpInSeoulOnly | 만들고 지우는 작업만 | 나열한 작업이 곧 "이번 미션에 필요한 작업"입니다. S3/RDS는 한 줄도 없고, `ec2:*` 같은 와일드카드도 쓰지 않았고, 서울 리전 조건이 붙어 있습니다 |

**일부러 넣지 않은 것.** Elastic IP(`AllocateAddress` 등)와 인스턴스 Stop/Start 작업입니다. 이번 실습에서는 쓰지 않기로 했기 때문에, 실수로 Elastic IP를 만들어 과금 사고가 나는 일도 권한 단계에서 막힙니다. 나중에 보너스(HTTPS)에 Elastic IP가 필요해지면 그때 필요한 작업만 추가하세요.

**JSON 저장 시 경고가 나오면.** 편집기가 철자가 틀린 작업 이름(`Unknown action`)이나 따옴표 누락을 빨간 줄로 알려 줍니다. 복사할 때 따옴표나 쉼표가 빠졌는지 보세요.

### 1-2. IAM 사용자 만들기

1. 왼쪽 `사용자(Users)` → `사용자 생성(Create user)`.
2. 사용자 이름 `codyssey-lab`.
3. `AWS Management Console에 대한 사용자 액세스 권한 제공` 을 체크하고 `IAM 사용자를 생성하고 싶습니다(I want to create an IAM user)` 를 고릅니다. (Identity Center를 권하는 안내가 보여도 이번에는 IAM 사용자를 선택합니다.)
4. 콘솔 암호는 `사용자 지정 암호` 로 직접 정하고, 다음 로그인 시 변경을 요구할지는 선택합니다.
5. 권한 설정에서 `직접 정책 연결(Attach policies directly)` → 방금 만든 `codyssey-ec2-vpc-seoul-only` 만 체크합니다. 다른 정책은 체크하지 않습니다.
6. 태그에 `Project = codyssey-aws` 를 추가하고 `사용자 생성`.
7. 완료 화면에 나오는 **로그인 URL**(`https://<12자리 계정ID>.signin.aws.amazon.com/console`)을 메모합니다.

**하지 말 것.** 사용자를 만든 뒤 `액세스 키 만들기` 는 누르지 않습니다. 이번 실습은 콘솔만 쓰고, 액세스 키는 유출되면 그대로 사고가 되는 비밀번호입니다.

### 1-3. 루트 로그아웃, IAM 사용자로 로그인

1. 루트에서 로그아웃합니다. 이제부터 실습의 모든 작업은 IAM 사용자로 합니다.
2. 메모한 로그인 URL로 들어가 계정 ID, 사용자 이름 `codyssey-lab`, 암호로 로그인합니다.
3. 콘솔 우측 상단에서 리전을 `아시아 태평양(서울) ap-northeast-2` 로 바꿉니다.
4. EC2 콘솔의 `인스턴스` 화면을 열어 오류 없이 빈 목록이 보이는지 확인합니다. (조회 권한이 정상이라는 뜻입니다.)
5. 선택 사항: 우측 상단 계정 메뉴의 `보안 자격 증명` 에서 이 사용자에게도 MFA를 켭니다.

### 1-4. 확인과 스크린샷

IAM → 사용자 → `codyssey-lab` 상세 화면에서 두 가지를 확인합니다.

- `권한` 탭: 직접 연결된 정책이 `codyssey-ec2-vpc-seoul-only` 하나뿐이고 `AdministratorAccess` 가 없다.
- `보안 자격 증명` 탭: 액세스 키가 0개다.

**스크린샷.** `01-iam-user-policy.png` — 권한 탭(정책 목록)이 보이게 찍고 계정 ID는 가립니다.

### 막히면

| 증상 | 의심할 곳 |
| --- | --- |
| 이후 Step에서 `UnauthorizedOperation` 또는 "You are not authorized to perform this operation" | 오류 메시지 안의 `ec2:...` 작업 이름을 찾아 정책의 `BuildAndCleanUpInSeoulOnly` 목록에 **그것 하나만** 추가합니다(IAM → 정책 → 정책 편집 → JSON → 저장, 즉시 적용). 어떤 작업이 왜 필요했는지 메모하세요. 이 경험은 트러블슈팅 보고서의 훌륭한 사례가 됩니다 |
| 인스턴스 시작 화면에서 AMI 목록이 비어 있거나 로딩 오류 | `ssm:` 또는 `ec2:DescribeImages` 관련 권한 오류입니다. 메시지의 작업 이름을 확인하세요 |
| 정책 만들다 막혀 시간이 너무 걸릴 때의 비상 대안 | AWS 관리형 정책 `AmazonEC2FullAccess` 를 연결합니다. EC2/VPC 범위 안이라 미션 문구에는 맞지만 필요 이상으로 넓은 권한이므로, 쓰면 README에 "시간 제약으로 관리형 정책 사용, 사용자 정의 정책이 더 엄격한 최소권한"이라고 사실대로 적습니다 |

**설명 연습.** "최소 권한을 어떻게 적용했나요?" → 이번 작업에 필요한 EC2/VPC 작업만 나열해 허용했고, S3·RDS 같은 서비스는 주지 않았고, 서울 리전 조건을 걸었습니다. 권한이 모자라면 오류 메시지의 작업 이름을 보고 필요한 것만 추가했습니다.

## Step 2–3. VPC와 퍼블릭 서브넷

### Step 2. VPC 만들기

**목표.** `codyssey-vpc` (10.0.0.0/16) 가 Available 상태다.

**왜 하는가.** VPC는 AWS 안에 만드는 나만의 격리된 가상 네트워크입니다. 이후 모든 리소스(서브넷, 게이트웨이, 서버)가 이 안에 놓입니다.

**따라하기**

1. 콘솔 검색창에 `VPC` 를 입력해 VPC 콘솔을 열고, 리전이 서울인지 확인합니다.
2. `VPC 생성(Create VPC)` 을 누릅니다.
3. `생성할 리소스` 에서 **`VPC만(VPC only)`** 을 선택합니다. `VPC 등(VPC and more)` 마법사는 서브넷과 NAT Gateway까지 한꺼번에 만들어 주는데, NAT Gateway는 시간당 요금이 있고 이번 미션에 필요 없으며, 각 부품을 직접 만들어 봐야 연결 관계가 눈에 들어오기 때문에 쓰지 않습니다.
4. 이름 태그 `codyssey-vpc`, IPv4 CIDR `10.0.0.0/16` (직접 입력), IPv6 CIDR은 없음, 테넌시는 기본값.
5. 태그에 `Project` = `codyssey-aws` 를 추가하고 `VPC 생성`.

**확인**

- VPC 목록에서 `codyssey-vpc` 의 상태가 `Available`, IPv4 CIDR이 `10.0.0.0/16` 이다.
- 목록에 `172.31.0.0/16` 짜리 VPC가 따로 있다면 AWS가 미리 만들어 둔 **기본 VPC**입니다. 건드리지 않고, 이후 드롭다운에서 헷갈려 고르지 않도록 주의합니다.
- `codyssey-vpc` 를 선택하고 `리소스 맵(Resource map)` 탭을 열어 봅니다. 아직 서브넷도 게이트웨이도 없고, VPC를 만들 때 자동으로 생기는 **메인 라우트 테이블 1개**만 보일 것입니다. 기본 보안 그룹과 기본 NACL도 함께 만들어져 있습니다. (이 "저절로 생긴 것들"이 나중에 정리할 때 VPC와 함께 사라지는 것들입니다.)

**스크린샷.** `02-vpc.png` — VPC 목록 또는 상세에서 이름, 상태 Available, CIDR이 보이게.

**막히면.** `Invalid CIDR` 는 숫자나 슬래시 오타입니다. 목록에 안 보이면 리전을 확인합니다.

**설명 연습.** "10.0.0.0/16 은 주소가 몇 개이고, 왜 이 대역을 골랐나요?" → 앞 16비트가 고정이라 2^16 = 65,536개이고, 10.x.x.x 는 사설 IP 대역이라 인터넷과 충돌하지 않으며 AWS가 허용하는 가장 큰 크기(/16)라 서브넷을 나누기 넉넉합니다.

### Step 3. 퍼블릭 서브넷 만들기

**목표.** `codyssey-public-subnet` (10.0.1.0/24, ap-northeast-2a) 이 있고 자동 퍼블릭 IP 할당이 켜져 있다.

**왜 하는가.** 서버는 VPC가 아니라 서브넷 안에 놓입니다. 서브넷은 가용 영역 1개에 속하는 VPC의 한 구역입니다.

**따라하기**

1. VPC 콘솔 왼쪽 `서브넷(Subnets)` → `서브넷 생성(Create subnet)`.
2. `VPC ID` 에서 **`codyssey-vpc`** 를 고릅니다. (기본 VPC가 먼저 보일 수 있으니 이름을 확인하세요.)
3. 서브넷 이름 `codyssey-public-subnet`, 가용 영역 `아시아 태평양(서울) / ap-northeast-2a`, IPv4 서브넷 CIDR 블록 `10.0.1.0/24`.
4. 태그 `Project` = `codyssey-aws` 를 추가하고 `서브넷 생성`.
5. 만든 서브넷을 체크하고 `작업(Actions)` → `서브넷 설정 편집(Edit subnet settings)` → `퍼블릭 IPv4 주소 자동 할당 활성화(Enable auto-assign public IPv4 address)` 를 켜고 저장합니다.

**확인**

- 서브넷 상세에서 `IPv4 CIDR 10.0.1.0/24`, 가용 영역 `ap-northeast-2a`, VPC `codyssey-vpc`.
- `사용 가능한 IPv4 주소` 가 **251**로 나온다. 256개 중 AWS가 서브넷마다 5개(네트워크 주소, VPC 라우터, DNS, 예약, 브로드캐스트 용도)를 쓰기 때문입니다. 이 숫자가 보이면 "AWS 예약 주소 5개"를 직접 확인한 것입니다.
- `퍼블릭 IPv4 주소 자동 할당` 이 `예`.

**아직은 "퍼블릭" 서브넷이 아닙니다.** 이름에 public 을 붙였을 뿐, 인터넷으로 나가는 길(라우트)이 없습니다. 퍼블릭 서브넷의 정의는 이름이 아니라 **라우트 테이블에 인터넷 게이트웨이로 가는 경로가 있는 서브넷**입니다. 다음 두 Step에서 그 길을 만듭니다.

**스크린샷.** `03-subnet.png` — 서브넷 상세(CIDR, 가용 영역, 사용 가능한 IPv4 251).

**막히면.** 서브넷 CIDR 오류(`CIDR block ... is not within the VPC range`)는 VPC 범위(10.0.0.0/16) 밖의 값을 쓴 경우입니다. 서브넷끼리 범위가 겹쳐도 같은 종류의 오류가 납니다.

**설명 연습.** "서브넷은 리전과 가용 영역 중 어디에 속하나요? 사용 가능 주소가 251개인 이유는?" → 가용 영역 1개에 속하고, /24 의 256개 중 AWS 예약 5개를 뺀 251개입니다.

## Step 4–5. 인터넷 게이트웨이와 라우트 테이블

### Step 4. 인터넷 게이트웨이 만들고 연결하기

**목표.** `codyssey-igw` 가 `codyssey-vpc` 에 **Attached** 상태로 연결되어 있다.

**왜 하는가.** 인터넷 게이트웨이(IGW)는 VPC의 정문입니다. 인터넷과 VPC 사이를 오가는 트래픽을 통과시키고, 퍼블릭 IP와 인스턴스의 사설 IP를 1:1로 바꿔 줍니다. IGW 자체에는 요금이 없습니다.

**따라하기**

1. VPC 콘솔 왼쪽 `인터넷 게이트웨이(Internet gateways)` → `인터넷 게이트웨이 생성`.
2. 이름 태그 `codyssey-igw`, 태그 `Project` = `codyssey-aws` → 생성.
3. 만든 직후 상태가 **`Detached`(분리됨)** 인 것을 확인합니다. 만들기만 해서는 아무 일도 일어나지 않는다는 것을 눈으로 보는 순간입니다.
4. `작업(Actions)` → `VPC에 연결(Attach to VPC)` → `codyssey-vpc` 선택 → 연결.

**확인.** 상태가 `Attached`, 연결된 VPC ID가 `codyssey-vpc` 의 ID와 같다.

**스크린샷.** `04-igw-attached.png` — 상태 Attached와 VPC ID가 보이게.

**막히면.** 연결 화면에서 VPC 드롭다운에 `codyssey-vpc` 가 안 보이면 이미 다른 IGW가 붙어 있는 것입니다. VPC 하나에는 IGW 하나만 연결됩니다. 실수로 IGW를 두 개 만들었다면 안 쓰는 쪽을 삭제합니다.

**설명 연습.** "인터넷 게이트웨이는 무슨 일을 하나요?" → VPC와 인터넷을 연결하는 문이고, 퍼블릭 IP와 사설 IP를 서로 바꿔 줍니다. 만들기만 하면 안 되고 VPC에 연결하고 라우트에 경로를 넣어야 합니다.

### Step 5. 라우트 테이블 만들기: 인터넷으로 가는 길 내기

**목표.** `codyssey-public-rt` 에 `0.0.0.0/0 → codyssey-igw` 경로가 있고, `codyssey-public-subnet` 이 이 테이블에 **명시적으로 연결**되어 있다.

**왜 하는가.** 서브넷의 서버가 인터넷으로 나가려면 "여기 말고 모르는 주소는 다 인터넷 게이트웨이로 보내라"는 안내표가 필요합니다. 이 표가 있는 서브넷이 퍼블릭 서브넷입니다.

**메인 라우트 테이블을 고치지 않는 이유.** VPC를 만들면 자동으로 메인 라우트 테이블이 생기고, 따로 연결하지 않은 서브넷은 모두 메인을 씁니다. 메인에 인터넷 경로를 넣으면 이후 만드는 모든 서브넷이 자동으로 공개되어 사고가 나기 쉽습니다. 공개할 서브넷만 전용 라우트 테이블에 연결하는 편이 안전하고 구조도 명확합니다.

**따라하기**

1. VPC 콘솔 왼쪽 `라우트 테이블(Route tables)` → `라우트 테이블 생성`.
2. 이름 `codyssey-public-rt`, VPC `codyssey-vpc`, 태그 추가 → 생성.
3. 만든 라우트 테이블을 선택하고 아래 `라우트(Routes)` 탭 → `라우트 편집(Edit routes)` → `라우트 추가`.
   - 대상(Destination): `0.0.0.0/0`
   - 타겟(Target): `인터넷 게이트웨이(Internet Gateway)` → `codyssey-igw`
   - `변경 사항 저장`.
4. `서브넷 연결(Subnet associations)` 탭 → `서브넷 연결 편집` → `codyssey-public-subnet` 체크 → `연결 저장`.

**확인**

- `라우트` 탭에 정확히 두 줄이 있다. `10.0.0.0/16 → local (Active)`, `0.0.0.0/0 → igw-… (Active)`.
- `서브넷 연결` 탭의 `명시적 서브넷 연결` 에 `codyssey-public-subnet` 이 있다.
- `codyssey-vpc` 의 `리소스 맵` 을 열면 서브넷 → 라우트 테이블 → 인터넷 게이트웨이로 이어지는 선이 보인다. 이 그림은 다이어그램을 그릴 때 좋은 참고가 됩니다.

**스크린샷.** `05-route-table.png` (라우트 탭), `05b-route-assoc.png` (서브넷 연결 탭), `05c-resource-map.png` (리소스 맵, 선택).

**막히면**

| 증상 | 원인과 해결 |
| --- | --- |
| 타겟 목록에 `codyssey-igw` 가 없다 | IGW가 Detached 이거나 다른 VPC에 붙어 있습니다. Step 4 확인 |
| 경로는 넣었는데 나중에 인터넷이 안 된다 | **서브넷 연결(4번)을 빼먹은 경우가 가장 흔합니다.** 연결 안 된 서브넷은 메인 라우트 테이블(local만 있음)을 씁니다 |
| 라우트 테이블이 다른 VPC에 만들어졌다 | 생성 화면의 VPC가 기본 VPC로 되어 있던 경우. 삭제하고 다시 만듭니다 |

**설명 연습** (소리 내어 답해 보세요)

1. 퍼블릭 서브넷과 프라이빗 서브넷의 차이는? → 이름이 아니라 라우트 테이블입니다. 퍼블릭은 `0.0.0.0/0 → IGW` 경로가 있고 프라이빗은 없습니다.
2. 목적지가 10.0.1.5 이면 어디로, 8.8.8.8 이면 어디로 가나요? → 10.0.1.5 는 `10.0.0.0/16` 에 일치해 `local`, 8.8.8.8 은 `0.0.0.0/0` 에만 일치해 IGW로 갑니다. 여러 경로가 일치하면 범위가 가장 좁은 쪽이 이깁니다.

## Step 6–7. 보안 그룹과 키 페어

### Step 6. 보안 그룹 만들기

**목표.** `codyssey-web-sg` 의 인바운드 규칙이 정확히 두 줄이다. `TCP 80 ← 0.0.0.0/0`, `TCP 22 ← 내 IP/32`.

**왜 하는가.** 보안 그룹은 서버 앞의 문지기입니다. 규칙에 없는 인바운드는 전부 막힙니다. 미션의 접근 제어 요구사항 네 가지가 모두 여기서 결정됩니다.

**따라하기**

1. EC2 콘솔 왼쪽 `네트워크 및 보안` → `보안 그룹(Security Groups)` → `보안 그룹 생성`. (VPC 콘솔의 `보안` 메뉴에도 같은 화면이 있습니다.)
2. 보안 그룹 이름 `codyssey-web-sg`.
3. 설명(Description)은 **영문으로** 적습니다. 예: `HTTP from anywhere and SSH from my IP`. 한글 설명은 거부될 수 있습니다.
4. `VPC` 칸을 **`codyssey-vpc`** 로 바꿉니다. 기본값이 기본 VPC로 되어 있는 경우가 많습니다. 여기서 틀리면 나중에 인스턴스에 이 보안 그룹을 붙일 수 없습니다.
5. `인바운드 규칙` → `규칙 추가`를 두 번 합니다.

| 유형(Type) | 프로토콜 | 포트 범위 | 소스(Source) | 의미 |
| --- | --- | --- | --- | --- |
| HTTP | TCP | 80 | `Anywhere-IPv4` (0.0.0.0/0) | 누구나 웹 서비스에 접속 |
| SSH | TCP | 22 | `내 IP(My IP)` → `x.x.x.x/32` 로 자동 입력 | 나만 서버 관리 |

6. `내 IP` 를 고르면 자동으로 채워지는 값이 Step 0에서 메모한 공인 IP와 같은지 비교합니다. 다르면(VPN 등) 메모한 IP를 `/32` 를 붙여 직접 입력합니다.
7. 태그 `Project` = `codyssey-aws` 를 추가하고 `보안 그룹 생성`.

**아웃바운드는 건드리지 않습니다.** 새 보안 그룹에는 "모든 트래픽 → 0.0.0.0/0" 아웃바운드가 자동으로 들어 있습니다. 이것은 제가 만든 규칙이 아니라 AWS 기본값이고, 서버가 `apt` 로 패키지를 받고 `curl https://example.com` 을 하려면 필요합니다. 미션의 "전체 포트 허용 금지"는 인바운드를 두고 한 말이므로 README에 "아웃바운드는 기본값 유지, 인바운드만 최소화" 한 줄을 적어 오해를 막습니다.

**하지 말 것 두 가지.** SSH 소스를 `Anywhere` 로 두는 것, 유형을 `모든 트래픽(All traffic)` 으로 두는 것. 둘 다 미션 요구사항 위반이고 실제로 공격받기 쉬운 설정입니다.

**확인**

- 보안 그룹 상세 → `인바운드 규칙` 탭에 **정확히 두 줄**.
- 22번의 소스가 `내IP/32` 이고 `0.0.0.0/0` 이 아니다.
- 보안 그룹의 VPC ID가 `codyssey-vpc` 의 ID와 같다.

**스크린샷.** `06-sg-inbound.png` — 인바운드 규칙 탭 (SG 이름, VPC ID, 두 줄이 보이게).

**막히면.** 소스 드롭다운에 `내 IP` 가 안 보이면 브라우저가 IPv6 주소를 쓰고 있을 수 있습니다. 이 경우 `curl.exe https://checkip.amazonaws.com` 값에 `/32` 를 붙여 직접 입력합니다.

**설명 연습**

1. "SSH를 왜 내 IP/32 로만 열었나요?" → 인터넷의 자동 공격은 열린 22번 포트를 계속 두드립니다. 관리용 포트는 관리자 한 명에게만 열어 공격 표면을 줄입니다. `/32` 는 정확히 IP 하나입니다.
2. "보안 그룹은 stateful 이 무슨 뜻인가요?" → 허용된 요청에 대한 응답은 따로 규칙이 없어도 자동으로 돌아간다는 뜻입니다.

### Step 7. 키 페어 만들기

**목표.** `codyssey-key.pem` 을 받아 저장소 밖 폴더에 두고 권한을 본인만 읽도록 제한했다.

**왜 하는가.** SSH는 비밀번호 대신 키로 인증합니다. 서버에는 공개키가, 내 PC에는 개인키(.pem)가 있고, 개인키는 네트워크로 전송되지 않습니다. 개인키를 잃으면 접속할 수 없고, 유출되면 서버가 뚫립니다.

**따라하기**

1. EC2 콘솔 → `네트워크 및 보안` → `키 페어(Key pairs)` → `키 페어 생성`.
2. 이름 `codyssey-key`, 유형 `RSA`, 개인 키 파일 형식 `.pem`, 태그 추가 → 생성.
3. 브라우저가 `codyssey-key.pem` 을 자동으로 내려받습니다. **이 파일은 이때 한 번만 받을 수 있습니다.**
4. 저장소 밖의 안전한 폴더로 옮기고 권한을 제한합니다.

Windows PowerShell:

```powershell
New-Item -ItemType Directory -Force $HOME\.ssh
Move-Item $HOME\Downloads\codyssey-key.pem $HOME\.ssh\
icacls $HOME\.ssh\codyssey-key.pem /inheritance:r
icacls $HOME\.ssh\codyssey-key.pem /grant:r "$($env:USERNAME):R"
```

Mac/Linux:

```bash
mkdir -p ~/.ssh
mv ~/Downloads/codyssey-key.pem ~/.ssh/
chmod 400 ~/.ssh/codyssey-key.pem
```

**확인**

- EC2 → 키 페어 목록에 `codyssey-key` 가 있다.
- 파일이 `.ssh` 폴더에 있고, 작업 저장소 안에는 없다. 저장소 폴더에서 `git status` 를 실행했을 때 `.pem` 이 나타나지 않으면 됩니다.

**막히면.** 파일을 잃어버렸다면 같은 키를 다시 받을 수 없습니다. 새 키 페어를 만들고 인스턴스도 새로 만들어야 합니다.

**설명 연습.** "키 페어는 어떻게 인증하나요?" → 서버에 공개키, 내 PC에 개인키가 있고 개인키로 서명한 응답이 공개키와 맞으면 통과합니다. 개인키 자체는 네트워크로 가지 않아 비밀번호 추측 공격이 통하지 않습니다.

## Step 8. EC2 인스턴스 시작

**목표.** `codyssey-web` 인스턴스 1대가 `codyssey-public-subnet` 에서 `running`, 상태 검사 `2/2 통과`, 퍼블릭 IPv4 주소가 붙은 상태다.

**왜 하는가.** 지금까지 만든 네트워크 위에 실제 서버를 올립니다. 이 화면의 선택 하나하나(VPC, 서브넷, 퍼블릭 IP, 보안 그룹)가 미션의 "외부에서 접속 가능" 조건과 직결됩니다.

**시작 버튼을 누르기 전, 이 여섯 줄을 소리 내어 읽으세요.**

| 항목 | 반드시 이 값 | 틀리면 |
| --- | --- | --- |
| VPC | `codyssey-vpc` | 기본 VPC에 만들어져 미션 구성이 무너짐 |
| 서브넷 | `codyssey-public-subnet` | 다른 서브넷이면 인터넷 경로 없음 |
| 퍼블릭 IP 자동 할당 | 활성화 | 외부 접속도 아웃바운드도 안 됨 |
| 보안 그룹 | 기존 `codyssey-web-sg` 선택 | 새로 만들면 규칙이 달라짐 |
| 인스턴스 유형 | `t3.micro` (프리 티어 사용 가능 표시) | 표시 없는 유형은 과금 |
| 스토리지 | 8GiB gp3 그대로 | 늘리면 요구사항 이탈 |

**따라하기**

1. EC2 콘솔 → `인스턴스(Instances)` → `인스턴스 시작(Launch instances)`.
2. `이름 및 태그`: 이름 `codyssey-web`. `추가 태그 추가` 를 눌러 키 `Project`, 값 `codyssey-aws`, 리소스 유형은 `인스턴스` 와 `볼륨` 을 모두 체크합니다. (볼륨에도 태그가 있어야 정리할 때 남은 디스크를 찾기 쉽습니다.)
3. `애플리케이션 및 OS 이미지(AMI)`: `Ubuntu` 를 고르고 `프리 티어 사용 가능` 표시가 있는 **LTS** 버전을 선택합니다. 아키텍처는 `64비트(x86)` 로 둡니다. (arm64 AMI는 t3 계열과 맞지 않습니다.)
4. `인스턴스 유형`: `t3.micro`. 옆에 `프리 티어 사용 가능` 이 표시되는지 확인합니다. 이 표시가 없으면 내 계정은 프리티어 대상이 아닌 것이니 Step 0의 판단대로 하루 안에 끝내고 삭제하세요.
5. `키 페어(로그인)`: `codyssey-key`.
6. `네트워크 설정` 의 `편집(Edit)` 을 눌러 아래 순서대로 바꿉니다. **VPC를 먼저 바꿔야** 서브넷과 보안 그룹 목록이 그 VPC 것으로 걸러집니다.
   - VPC: `codyssey-vpc`
   - 서브넷: `codyssey-public-subnet`
   - 퍼블릭 IP 자동 할당: `활성화(Enable)`
   - 방화벽(보안 그룹): `기존 보안 그룹 선택` → `codyssey-web-sg`
7. `스토리지 구성`: 기본 `1x 8 GiB gp3` 루트 볼륨을 그대로 둡니다.
8. `고급 세부 정보` 는 건드리지 않습니다. 사용자 데이터(User data)도 비웁니다. 서버 안에서 직접 설치하며 배우는 것이 이번 목적입니다.
9. 오른쪽 요약에서 인스턴스 수가 `1` 인지 확인하고 `인스턴스 시작`.
10. `모든 인스턴스 보기` 를 눌러 목록으로 갑니다.

**확인 (1\~3분 걸립니다)**

- 상태가 `대기 중(pending)` → `실행 중(running)`, 상태 검사가 `초기화 중` → `2/2 검사 통과`. 처음 1\~2분의 초기화는 정상입니다.
- 인스턴스를 선택하고 `세부 정보` 탭에서 다음을 읽어 **메모장에 적습니다**.
  - 퍼블릭 IPv4 주소: 이번 실습 내내 쓸 주소 (예: `3.x.x.x`)
  - 프라이빗 IPv4 주소: `10.0.1.` 로 시작해야 정상
  - VPC ID, 서브넷 ID가 `codyssey-vpc`, `codyssey-public-subnet` 의 것인지
- `보안` 탭에서 보안 그룹이 `codyssey-web-sg` 인지, `스토리지` 탭에서 루트 볼륨이 8GiB이고 `종료 시 삭제` 가 `예` 인지 봅니다. 마지막 항목은 정리 단계에서 EBS가 같이 사라지는 근거입니다.

**스크린샷.** `07-ec2-running.png` — 인스턴스 목록(running, 2/2 통과)과 세부 정보의 퍼블릭 IPv4, 프라이빗 IPv4, VPC/서브넷이 함께 보이게. 한 화면에 안 들어가면 `07a`, `07b` 로 나눕니다.

**지금부터 지킬 규칙.** 증빙을 다 찍을 때까지 인스턴스를 `Stop` 하거나 `Start` 하지 않습니다. 자동 할당 퍼블릭 IP가 반환되어 주소가 바뀌고, README의 주소와 스크린샷의 주소가 달라집니다. 재부팅(Reboot)은 IP가 유지되므로 괜찮습니다.

**막히면**

| 증상 | 원인과 해결 |
| --- | --- |
| 시작이 `UnauthorizedOperation` 으로 실패 | Step 1 정책에 빠진 작업이 있습니다. 메시지 속 `ec2:...` 이름 하나를 추가하고 다시 시도합니다 |
| 보안 그룹 목록에 `codyssey-web-sg` 가 없다 | 네트워크 설정의 VPC가 `codyssey-vpc` 가 아닙니다. VPC부터 다시 고릅니다 |
| 시작 후 퍼블릭 IPv4가 비어 있다 | 퍼블릭 IP 자동 할당이 꺼져 있었습니다. 이미 만든 인스턴스에는 나중에 켤 수 없으므로 인스턴스를 **종료**하고 설정을 켠 채 다시 만드는 것이 가장 깔끔합니다 (Elastic IP로 때우면 정리 부담이 늘어납니다) |
| 상태 검사가 5분 넘게 `초기화 중` | 인스턴스 선택 → `작업` → `모니터링 및 문제 해결` → `시스템 로그 가져오기` 로 부팅 메시지를 봅니다 |
| 인스턴스 유형 목록에서 `프리 티어` 표시가 없다 | 계정이 프리티어 대상이 아니거나 해당 유형이 대상이 아닙니다. Billing의 Free Tier 화면을 다시 확인합니다 |

**설명 연습**

1. "인스턴스에는 왜 IP가 두 개(10.0.1.x 와 퍼블릭)인가요?" → 서버 자신은 사설 IP만 알고, 퍼블릭 IP는 인터넷 게이트웨이가 사설 IP와 1:1로 바꿔 주는 주소라서 `ip addr` 에도 보이지 않습니다.
2. "Stop 과 Terminate 의 차이는?" → Stop은 서버만 끄고 디스크(EBS)는 남겨 요금이 계속 나오며 자동 퍼블릭 IP는 바뀝니다. Terminate는 서버를 삭제하고, 종료 시 삭제로 설정된 볼륨도 함께 지웁니다.

## Step 9. SSH 접속과 아웃바운드 확인

**목표.** 내 PC에서 SSH로 서버에 들어가고, 서버 안에서 `curl https://example.com` 이 성공한다.

**왜 하는가.** 미션의 "SSH 접속"과 "인스턴스에서 인터넷으로 아웃바운드 통신" 두 요구사항을 이 Step에서 한 번에 증명합니다. 특히 `curl` 이 성공하면 **라우트 테이블, 인터넷 게이트웨이, 퍼블릭 IP가 모두 정상**이라는 뜻이라, 네트워크 구성 전체의 합격 도장이 됩니다.

**따라하기**

1. 터미널(Windows는 PowerShell)을 엽니다. `ssh -V` 를 쳐서 버전이 나오는지 봅니다. 안 나오면 Windows `설정 → 앱 → 선택적 기능` 에서 `OpenSSH 클라이언트` 를 설치합니다.
2. 접속합니다. `<퍼블릭IP>` 자리에 Step 8에서 메모한 주소를 **꺾쇠 없이** 넣습니다.

```powershell
ssh -i $HOME\.ssh\codyssey-key.pem ubuntu@<퍼블릭IP>
```

Mac/Linux: `ssh -i ~/.ssh/codyssey-key.pem ubuntu@<퍼블릭IP>`

3. 처음 접속하면 `Are you sure you want to continue connecting (yes/no...)?` 가 나옵니다. `yes` 를 입력합니다. 서버의 지문을 내 PC가 처음 저장하는 과정입니다.
4. 프롬프트가 `ubuntu@ip-10-0-1-xx:~$` 로 바뀌면 서버 안입니다. 아래 명령을 한 줄씩 실행하며 출력을 읽어 봅니다.

```bash
whoami
ip addr
curl -sI https://example.com
curl -s https://example.com | head -n 8
```

| 명령 | 기대하는 결과 | 읽는 법 |
| --- | --- | --- |
| `whoami` | `ubuntu` | Ubuntu AMI의 기본 로그인 사용자 |
| `ip addr` | `10.0.1.x` 만 보임, 퍼블릭 IP는 **안 보임** | 정상입니다. 퍼블릭 IP는 인터넷 게이트웨이가 변환해 주는 주소라 서버 안에는 없습니다 |
| `curl -sI https://example.com` | 첫 줄 `HTTP/2 200` | `-I` 는 헤더만, `-s` 는 진행 표시 숨김. 200이면 인터넷으로 나갔다 돌아온 것 |
| `curl -s ... \| head -n 8` | `<!doctype html>` 과 `Example Domain` 이 보임 | 실제 페이지 내용까지 받아 온 것 |

5. (선택, 개념 확인) 서버 안에서 자기 퍼블릭 IP 확인하기. `ip addr` 에는 안 나오지만 인스턴스 메타데이터 서비스에 물어보면 알려 줍니다.

```bash
TOKEN=$(curl -s -X PUT 'http://169.254.169.254/latest/api/token' -H 'X-aws-ec2-metadata-token-ttl-seconds: 21600')
curl -s -H "X-aws-ec2-metadata-token: $TOKEN" http://169.254.169.254/latest/meta-data/public-ipv4
```

출력된 주소가 콘솔의 퍼블릭 IPv4와 같으면 "서버는 사설 IP만 알고, 퍼블릭 IP는 바깥에서 변환된다"는 구조를 직접 확인한 것입니다.

**터미널은 두 개를 쓰세요.** 이 SSH 창은 "서버 안" 전용으로 열어 두고, 다음 Step에서 "내 PC" 전용 터미널을 하나 더 엽니다. 어느 창인지 헷갈리면 서버 안과 밖의 확인이 뒤섞입니다.

**확인**

- [ ] SSH 프롬프트가 `ubuntu@ip-10-0-1-…` 이다
- [ ] `curl -sI https://example.com` 의 첫 줄이 `HTTP/2 200` (또는 `HTTP/1.1 200 OK`)

**스크린샷.** `08-ssh-outbound.png` — 프롬프트(`ubuntu@ip-10-0-1-…`), `ip addr` 일부, `curl` 의 200 응답이 한 화면에 보이게. 퍼블릭 IP가 주소 입력줄에 보여도 괜찮습니다.

**막히면 (SSH 오류는 메시지로 원인이 갈립니다)**

| 메시지 | 의미 | 먼저 볼 곳 |
| --- | --- | --- |
| `Connection timed out` | 패킷이 중간에서 버려짐 | ① `curl.exe https://checkip.amazonaws.com` 결과와 보안 그룹 22번 소스 비교 ② 입력한 IP가 콘솔의 퍼블릭 IPv4와 같은지 ③ 라우트 테이블 `0.0.0.0/0 → igw` 와 서브넷 연결 ④ 상태 검사 2/2 인지 |
| `Permission denied (publickey)` | 서버에는 닿았지만 인증 실패 | 사용자 이름이 `ubuntu` 인지(`ec2-user` 아님), `-i` 경로가 맞는지, 인스턴스를 만들 때 고른 키 페어가 `codyssey-key` 인지 |
| `UNPROTECTED PRIVATE KEY FILE` / `bad permissions` | 키 파일 권한이 넓음 | Step 7의 `icacls`(Windows) 또는 `chmod 400` 다시 실행 |
| `Could not resolve hostname` | 주소 입력 오타 | 꺾쇠 `<>` 를 그대로 넣지 않았는지 |
| `Connection refused` | 서버까지 왔는데 22번을 듣는 프로그램이 없음 (드묾) | 부팅 직후인지 확인하고 1\~2분 뒤 재시도 |
| `curl: (6) Could not resolve host` 또는 `curl` 이 멈춤 (서버 안) | 아웃바운드 실패 | 라우트 테이블, IGW Attached, 인스턴스 퍼블릭 IP, 서브넷 연결 |

`timed out` 은 "서버 앞의 네트워크"를, `refused` 는 "서버 안의 프로그램"을 먼저 의심하라는 신호입니다. 이 구분이 트러블슈팅의 첫걸음입니다.

**설명 연습.** "서버 안에서 `curl https://example.com` 이 성공했다는 건 무엇을 증명하나요?" → 서브넷의 라우트 테이블에 인터넷 게이트웨이 경로가 있고, 게이트웨이가 VPC에 연결되어 있고, 인스턴스에 퍼블릭 IP가 있고, 보안 그룹의 아웃바운드가 허용되어 있다는 것입니다.

## Step 10–12. Nginx 설치와 외부 접속 검증

### Step 10. Nginx 설치하고 서버 안에서 확인 (localhost)

**목표.** Nginx가 `active (running)` 이고, 서버 안에서 `curl http://localhost` 가 200을 돌려준다.

**왜 하는가.** 미션의 "웹 서버 실행"과 "localhost 200" 요구사항입니다. 또 "서버 안은 정상"을 먼저 확정해 두면, 나중에 밖에서 안 열릴 때 원인이 웹 서버가 아니라 네트워크 쪽이라고 바로 좁힐 수 있습니다.

**따라하기** (Step 9의 SSH 창에서)

```bash
sudo apt update
sudo apt install -y nginx
systemctl status nginx --no-pager
curl -I http://localhost
sudo ss -tlnp | grep ':80'
```

| 명령 | 하는 일 | 기대하는 결과 |
| --- | --- | --- |
| `sudo apt update` | 패키지 목록 갱신 | `Get:` 줄이 줄줄이 나옴. 이 명령 자체가 **아웃바운드 통신의 또 다른 증거**입니다 |
| `sudo apt install -y nginx` | Nginx 설치 | 끝에 오류 없이 프롬프트 복귀. Ubuntu는 설치하면 자동으로 켜집니다 |
| `systemctl status nginx --no-pager` | 서비스 상태 | 초록색 `active (running)` |
| `curl -I http://localhost` | 헤더만 요청 | 첫 줄 `HTTP/1.1 200 OK`, `Server: nginx/…` |
| `sudo ss -tlnp \| grep ':80'` | 80번 포트를 누가 듣는지 | `LISTEN … 0.0.0.0:80 … users:(("nginx",…))` |

`ss` 결과의 `0.0.0.0:80` 은 "모든 네트워크 인터페이스에서 80번을 듣는다"는 뜻입니다. 만약 `127.0.0.1:80` 이었다면 서버 자기 자신만 접속할 수 있어서 밖에서는 열리지 않습니다.

**확인**

- [ ] `active (running)`
- [ ] `curl -I http://localhost` 첫 줄이 `HTTP/1.1 200 OK`
- [ ] 80번을 nginx가 `0.0.0.0:80` 으로 듣고 있다

**스크린샷.** `09-localhost-200.png` — `systemctl status` 의 `active (running)` 과 `curl -I http://localhost` 의 `200 OK` 가 한 화면에 보이게.

**막히면**

| 증상 | 원인과 해결 |
| --- | --- |
| `Could not get lock /var/lib/dpkg/lock-frontend` | 부팅 직후 자동 업데이트가 패키지 도구를 쓰는 중입니다. 1\~2분 기다렸다 재시도 |
| `apt update` 가 멈추거나 `Could not resolve`/`Temporary failure` | 아웃바운드 문제. Step 9의 `curl -sI https://example.com` 부터 다시 확인 (라우트, IGW, 퍼블릭 IP) |
| `curl: (7) Failed to connect to localhost port 80` | Nginx가 꺼져 있음. `sudo systemctl start nginx` 후 `sudo journalctl -u nginx --no-pager -n 20` 로 이유 확인 |

### Step 11. 외부 접속 검증: A 또는 B 고르기

**목표.** 내 PC(서버 밖)에서 퍼블릭 IP로 접속해 정상 응답을 받고 스크린샷을 남긴다.

**왜 하는가.** 이것이 미션의 핵심 증빙입니다. 서버 안에서만 되는 것은 "서버가 떴다"이고, 밖에서 되는 것이 "인터넷에 공개했다"입니다.

| 방식 | 하는 일 | 증빙 |
| --- | --- | --- |
| A | 브라우저로 `http://<퍼블릭IP>` 접속, 기본 페이지 확인 | 브라우저 스크린샷 |
| B | `GET http://<퍼블릭IP>/health` 가 200과 고정 응답 `OK` 반환 | 터미널(또는 브라우저) 스크린샷 |

이 워크북은 **B를 권합니다.** Nginx 설정을 직접 고치고 문법 검사와 reload를 해 보는 연습이 되고, 일부러 틀렸을 때 404가 나오는 트러블슈팅 재료도 생깁니다. 어느 쪽을 고르든 README에는 하나를 분명히 적습니다. (A도 3분이면 되니 B를 하기 전에 기본 페이지를 브라우저로 한 번 열어 보는 것은 좋은 연습입니다.)

**11-0. 먼저 브라우저로 기본 페이지 열어 보기 (A 연습)**

내 PC 브라우저 주소창에 `http://<퍼블릭IP>` 를 입력합니다. `Welcome to nginx!` 가 보이면 성공입니다. 주소창에 `http://` 를 직접 쓰세요. 브라우저가 자동으로 `https://` 로 바꾸면 443번 포트는 열려 있지 않으므로 실패합니다. 이때는 경고 화면에서 http로 계속 진행하거나 주소를 다시 입력합니다. 주소창의 "안전하지 않음" 표시는 서버 고장이 아니라 HTTPS가 아닌 HTTP라는 뜻이라 정상입니다.

**11-1. B 방식: `/health` 만들기** (SSH 창에서)

1. 설정 파일을 엽니다.

```bash
sudo nano /etc/nginx/sites-available/default
```

2. 파일 안에서 `location / {` 줄을 찾고, 그 **바로 위**에 아래 블록을 추가합니다. 기존 줄(주석 포함)은 지우지 않습니다.

```nginx
    location = /health {
        default_type text/plain;
        return 200 'OK';
    }
```

추가하고 나면 `server { … }` 블록 안이 대략 이런 모양이어야 합니다.

```nginx
server {
    listen 80 default_server;
    listen [::]:80 default_server;
    root /var/www/html;
    index index.html index.htm index.nginx-debian.html;
    server_name _;

    location = /health {
        default_type text/plain;
        return 200 'OK';
    }

    location / {
        try_files $uri $uri/ =404;
    }
}
```

nano 사용법: 저장은 `Ctrl+O` 후 `Enter`, 종료는 `Ctrl+X`. 붙여 넣기는 터미널에서 마우스 오른쪽 클릭(또는 `Ctrl+Shift+V`)입니다.

3. **문법 검사를 먼저** 하고, 통과하면 적용합니다.

```bash
sudo nginx -t
sudo systemctl reload nginx
curl -i http://localhost/health
```

- `nginx -t` 에서 `syntax is ok` 와 `test is successful` 이 나와야 합니다. 실패하면 `reload` 를 하지 말고 오류 메시지의 줄 번호를 고칩니다. (틀린 설정을 둔 채 나중에 서비스를 재시작하면 Nginx가 아예 안 켜질 수 있습니다.)
- `curl -i http://localhost/health` 는 `HTTP/1.1 200 OK`, `Content-Type: text/plain`, 본문 `OK` 가 나와야 합니다.

**11-2. 내 PC에서 접속하기** (**새 터미널 창**, SSH 창이 아닙니다)

```powershell
curl.exe -i http://<퍼블릭IP>/health
```

Mac/Linux는 `curl -i http://<퍼블릭IP>/health`. 브라우저로 `http://<퍼블릭IP>/health` 를 열어도 `OK` 가 보입니다.

기대하는 결과:

```text
HTTP/1.1 200 OK
Server: nginx/…
Content-Type: text/plain
…

OK
```

**확인**

- [ ] 내 PC에서 응답 첫 줄이 `HTTP/1.1 200 OK`, 본문이 `OK`
- [ ] 명령(또는 주소창)에 적힌 IP가 콘솔의 퍼블릭 IPv4(07 스크린샷)와 같다

**스크린샷.** `10-external-access.png` — 명령줄에 퍼블릭 IP가 보이고 `200 OK` 와 `OK` 가 함께 보이는 내 PC 터미널 화면. 방식 A를 골랐다면 주소창에 IP가 보이는 브라우저 화면.

### Step 12. 접속 로그로 "도달했다"는 증거 확보 (선택, 강력 추천)

SSH 창에서 실행합니다.

```bash
sudo tail -n 5 /var/log/nginx/access.log
```

내 PC에서 보낸 요청이 한 줄로 남아 있습니다. 맨 앞의 IP가 Step 0에서 확인한 **내 공인 IP**와 같고, `"GET /health HTTP/1.1" 200 2` 가 보이면 요청이 실제로 서버까지 도달했고 응답 본문이 2바이트(`OK`)였다는 가장 확실한 증거입니다.

**스크린샷.** `11-nginx-access-log.png`.

서버 안의 OS 방화벽도 한 번 봅니다. `sudo ufw status` 가 `inactive` 이면 꺼져 있는 것이라 보안 그룹만 신경 쓰면 됩니다. `active` 라면 80번도 허용해야 외부에서 열립니다.

### 접속이 안 될 때: 층별 확인 순서

한 번에 하나씩, 아래 순서로 확인하면 어느 층이 문제인지 갈립니다.

| 순서 | 확인 | 어디서 | 실패하면 의심할 곳 |
| --- | --- | --- | --- |
| 1 | `curl -I http://localhost` | 서버 안 | Nginx 미설치·미실행·설정 오류 |
| 2 | `sudo ss -tlnp` | 서버 안 | 80이 아닌 포트, `127.0.0.1` 만 듣고 있음 |
| 3 | `curl -sI https://example.com` | 서버 안 | 라우트 테이블, IGW 연결, 퍼블릭 IP |
| 4 | `curl.exe -v --max-time 10 http://<IP>/health` | 내 PC | 보안 그룹 80번, IP 오타, 내가 쓰는 네트워크가 80을 막는지 |

3번이 성공하고 4번만 실패하면 라우팅은 정상이니 보안 그룹의 인바운드나 서버의 listen 설정을 봅니다. 4번을 학교·회사 망에서 하고 있다면 휴대폰 핫스팟으로 한 번 시험해 보세요(그 경우 SSH용 22번 소스의 "내 IP"도 바뀐다는 점은 기억하세요).

| 증상 | 의미 | 해결 |
| --- | --- | --- |
| 오래 기다리다 시간 초과 (`timed out`) | 패킷이 중간에서 버려짐 | 보안 그룹 80 규칙, `https://` 로 접속하지 않았는지, IP 오타 |
| `Connection refused` / `ERR_CONNECTION_REFUSED` | 서버까지 왔지만 듣는 프로그램이 없음 | `systemctl status nginx`, `ss -tlnp` |
| `/health` 가 `404 Not Found` | Nginx는 살아 있고 경로 설정이 없음 | `location = /health` 오타(`=` 빠짐), 블록 위치(`server` 밖), `reload` 누락 → `sudo nginx -t` 와 `/var/log/nginx/error.log` |
| `403 Forbidden` | 파일 권한 또는 index 파일 없음 | `ls -l /var/www/html`, `error.log` |

**설명 연습**

1. "외부 요청이 웹 서버까지 오려면 무엇이 필요하죠?" → IGW가 VPC에 연결되고 라우트에 `0.0.0.0/0 → IGW` 가 있어야 하고, 인스턴스에 퍼블릭 IP가 있어야 하고, 보안 그룹이 80번을 허용해야 하고, 서버 안에서 Nginx가 80번을 듣고 있어야 합니다.
2. "왜 localhost 와 외부 접속을 따로 확인했나요?" → 서버 안에서 200이면 웹 서버는 정상이라는 뜻이라, 밖에서만 안 될 때 원인을 네트워크(보안 그룹, 라우팅, 퍼블릭 IP)로 바로 좁힐 수 있기 때문입니다.

## Step 13. 증빙 모으기와 최소 권한 증명

**목표.** 정상 상태의 증빙을 빠짐없이 확보하고, "이 IAM 사용자는 S3 같은 무관한 서비스에 권한이 없다"는 것을 화면으로 남긴다. 이 Step이 끝나야 다음 Step에서 마음 놓고 서버를 일부러 망가뜨릴 수 있습니다.

**왜 하는가.** 정리 단계에서 리소스를 지우면 증빙 화면은 다시 만들 수 없습니다. 그리고 "무관한 서비스 권한을 주지 않았다"는 요구사항은 설정 화면을 보여 주는 것보다 "실제로 거부되는 화면"이 훨씬 설득력 있습니다.

### 13-1. 정상 상태 증빙 점검

지금까지 찍은 파일이 `docs/images/` 에 모두 있는지 확인합니다.

- [ ] `01-iam-user-policy.png`
- [ ] `02-vpc.png`
- [ ] `03-subnet.png`
- [ ] `04-igw-attached.png`
- [ ] `05-route-table.png`, `05b-route-assoc.png`
- [ ] `06-sg-inbound.png`
- [ ] `07-ec2-running.png`
- [ ] `08-ssh-outbound.png`
- [ ] `09-localhost-200.png`
- [ ] `10-external-access.png` (이 화면의 IP = 07의 퍼블릭 IPv4)
- [ ] `11-nginx-access-log.png` (선택)

**기준 상태(baseline) 기록.** 다음 Step에서 일부러 값을 바꿉니다. 원래 값을 아래처럼 메모장에 적어 두면 어떤 실수가 나도 되돌릴 수 있고, 트러블슈팅 보고서의 "변경 전" 값이 됩니다.

| 항목 | 정상 값 (내 값을 적으세요) |
| --- | --- |
| 인스턴스 퍼블릭 IPv4 |  |
| 내 공인 IP (보안 그룹 22번 소스) | `____/32` |
| 보안 그룹 인바운드 | 80 ← 0.0.0.0/0, 22 ← 내IP/32 |
| Nginx | active (running), `/health` → 200 `OK` |

### 13-2. 최소 권한 증명: S3 접근 거부 화면

IAM 사용자 `codyssey-lab` 으로 로그인한 상태에서 합니다.

1. 콘솔 검색창에 `S3` 를 입력해 S3 콘솔을 엽니다.
2. 버킷 목록 대신 **접근 거부("권한이 없습니다", "You don't have permissions to list buckets" 등)** 메시지가 보이는 것이 정상입니다.
3. 우측 상단에 사용자 이름 `codyssey-lab` 이 보이게 화면을 찍습니다. 계정 ID는 가립니다.

**스크린샷.** `12-iam-s3-denied.png`

**읽는 법.** EC2/VPC 화면은 되는데 S3는 거부되는 대비가 "권한을 이번 작업 범위로 좁혔다"는 증거입니다. 만약 S3가 열린다면 사용자에게 필요 이상의 정책(예: `AdministratorAccess`)이 붙어 있다는 뜻이니 즉시 Step 1의 확인으로 돌아가세요.

### 13-3. 민감 정보 가리기와 저장소에 기록

- 계정 ID(12자리 숫자), 이메일, 이름이 보이는 부분은 이미지 편집으로 가립니다.
- 퍼블릭 IP는 증빙에 필요하니 남겨도 됩니다. 실습 뒤 리소스를 지우면 접속되지 않습니다.
- 키 파일 경로나 내용이 찍힌 화면이 있으면 다시 찍습니다.

그리고 여기까지를 한 번 기록해 둡니다.

```bash
git add docs/images
git commit -m "docs: add evidence screenshots for working state"
```

**설명 연습.** "IAM 최소권한을 실제로 어떻게 증명했나요?" → 같은 사용자로 EC2 화면은 열리지만 S3 화면은 접근 거부가 나오는 것을 스크린샷으로 남겼습니다.

## Step 14. 일부러 깨뜨리고 고치기: 트러블슈팅 사례 만들기

**목표.** 장애를 직접 만들고 "증상 → 가설 → 검증 → 조치 → 결과 → 재발방지" 순서로 해결하며 증거를 남긴다. 최소 1건이 필수이고, 이 워크북은 2건을 권합니다(3건째는 보너스).

**왜 하는가.** 미션은 "서버를 만들 줄 아는가"가 아니라 "안 될 때 원인을 증거로 찾을 수 있는가"를 묻습니다. 정상 상태를 완성한 지금이 가장 안전하게 망가뜨려 볼 수 있는 시점입니다. 감으로 이것저것 바꾸지 않고 한 번에 하나만 바꾸는 습관도 여기서 익힙니다.

**실험 전 약속 4가지**

1. 증빙(Step 13)을 이미 확보했다.
2. 바꾸기 전 값을 메모했다 (기준 상태 표).
3. **한 번에 하나만** 바꾼다.
4. 규칙을 바꾼 뒤에는 이미 연결된 SSH 세션이 바로 끊기지 않을 수 있으므로(보안 그룹은 이미 맺어진 연결을 기억합니다), 확인은 **새 터미널에서 새로 접속**해서 합니다.

### 사례 1. SSH가 timed out: 22번 소스가 내 IP가 아닐 때

**재현**

1. 서버 안 SSH 창에서 `exit` 로 나옵니다.
2. 콘솔 → 보안 그룹 `codyssey-web-sg` → `인바운드 규칙` → `인바운드 규칙 편집`. **바꾸기 전 SSH 규칙의 소스 값을 적어 둡니다.**
3. SSH 규칙의 소스를 `203.0.113.1/32` 로 바꾸고 저장합니다. (문서 예시용으로 예약된 주소라 실제 누구의 IP도 아닙니다.)
4. 내 PC에서 접속합니다. 시간 초과를 빨리 보려면 `-o ConnectTimeout=10` 을 붙입니다.

```powershell
ssh -o ConnectTimeout=10 -i $HOME\.ssh\codyssey-key.pem ubuntu@<퍼블릭IP>
```

`Connection timed out` 이 나옵니다. **스크린샷 `13-ts1-before.png`** (오류 화면).

**가설과 검증** (이 표가 곧 보고서의 핵심입니다)

| 가설 | 검증 방법 | 예상되는 결과 | 판정 |
| --- | --- | --- | --- |
| ① 입력한 IP가 틀렸다 | 콘솔 퍼블릭 IPv4와 명령의 IP를 눈으로 비교 | 같다 | 기각 |
| ② 라우트·IGW·퍼블릭 IP·인스턴스가 비정상이다 | `curl.exe -I --max-time 10 http://<퍼블릭IP>/health` (80번은 그대로 열려 있음) | `200 OK` 가 오면 길과 서버는 정상 | 기각 |
| ③ 22번 소스가 내 현재 IP와 다르다 | `curl.exe https://checkip.amazonaws.com` 결과와 보안 그룹 22번 소스 비교 | 값이 다르다 | **확정** |

②의 요령이 중요합니다. 같은 서버의 **다른 포트(80)** 는 되는데 22만 안 되면, 길(라우트, 게이트웨이, 퍼블릭 IP)과 서버는 정상이고 22번 규칙만 문제라는 것을 한 번에 가를 수 있습니다. 표의 "예상되는 결과"는 제 예측이니, 보고서에는 **본인이 실제로 본 결과**를 적으세요.

**증거 스크린샷 `13b-ts1-evidence.png`**: 보안 그룹의 22번 소스 화면과 `checkip` 결과(두 값이 다름)를 한 장에, 또는 두 장으로.

**조치.** 22번 규칙의 소스를 `내 IP` 로 되돌립니다(메모해 둔 기준 값). 그 외에는 아무것도 바꾸지 않습니다.

**결과.** 위와 같은 `ssh` 명령으로 다시 접속해 성공합니다. **스크린샷 `14-ts1-after.png`**.

**재발 방지 예시.** 접속 전에 `checkip` 로 현재 IP 확인, 보안 그룹 규칙은 바꾸면 반드시 새 터미널로 재시험, 배포 체크리스트에 "SSH 소스 = 현재 공인 IP/32" 항목 추가. (본인 말로 쓰세요.)

### 사례 2. 서버 안은 200인데 밖은 timeout: 80번 규칙이 없을 때

**재현**

1. 사례 1 복구 후 SSH 접속이 되는 상태에서 시작합니다. SSH 창 하나, 내 PC 터미널 하나를 준비합니다.
2. 보안 그룹 인바운드에서 `HTTP 80` 규칙의 원래 값(`0.0.0.0/0`)을 메모하고 그 규칙을 **삭제**한 뒤 저장합니다.
3. 내 PC 터미널에서:

```powershell
curl.exe -v --max-time 10 http://<퍼블릭IP>/health
```

연결이 맺어지지 않고 10초 뒤 `Connection timed out`(`curl: (28)`)이 나옵니다. **스크린샷 `15-ts2-before.png`**.

**가설과 검증**

| 가설 | 검증 방법 | 예상되는 결과 | 판정 |
| --- | --- | --- | --- |
| ① Nginx가 꺼졌다 | SSH 창에서 `systemctl status nginx`, `curl -i http://localhost/health` | `active (running)`, `200 OK`. (꺼져 있었다면 timeout이 아니라 즉시 `refused` 가 나왔을 것) | 기각 |
| ② 라우트·IGW·퍼블릭 IP가 비정상이다 | 같은 서버에 **SSH가 성공**하는지 (SSH도 같은 길로 들어옴) | SSH 접속 정상 | 기각 |
| ③ 보안 그룹에 80번 인바운드가 없다 | 보안 그룹 인바운드 규칙 확인 | 22번만 있고 80이 없다 | **확정** |

**증거 스크린샷 `15b-ts2-evidence.png`**: `localhost/health` 200과 보안 그룹 인바운드 규칙(80 없음)이 보이게.

**조치.** HTTP(TCP 80), 소스 `0.0.0.0/0` 규칙을 다시 추가합니다.

**결과.** 내 PC에서 `curl.exe -i http://<퍼블릭IP>/health` → `200 OK`, 본문 `OK`. **스크린샷 `16-ts2-after.png`**.

**재발 방지 예시.** 배포 체크리스트에 "보안 그룹 80/22 규칙 확인" 추가, 점검 순서를 "서버 안 curl → 서버 밖 curl" 로 고정. (본인 말로 쓰세요.)

### 사례 3 (보너스). timed out 과 refused 는 어떻게 다른가

SSH 창에서 Nginx를 멈추고 내 PC에서 접속해 봅니다.

```bash
sudo systemctl stop nginx
```

```powershell
curl.exe -v --max-time 10 http://<퍼블릭IP>/health
```

이번에는 10초를 기다리지 않고 **즉시** `Connection refused` 가 나옵니다. 사례 2(시간 초과)와 비교하세요. `refused` 는 패킷이 서버까지 도착했는데 80번을 듣는 프로그램이 없다는 뜻이고, `timed out` 은 패킷이 서버에 닿기 전에 어딘가에서 버려졌다는 뜻입니다. 확인 후 반드시 복구합니다.

```bash
sudo systemctl start nginx
curl -I http://localhost
```

### 실험을 마치며: 정상 상태로 복귀했는지 확인

- [ ] 보안 그룹 인바운드가 다시 정확히 두 줄 (80 ← 0.0.0.0/0, 22 ← 내IP/32)
- [ ] 내 PC에서 `curl.exe -i http://<퍼블릭IP>/health` 가 `200 OK`
- [ ] SSH 접속이 된다
- [ ] Nginx가 `active (running)`

**설명 연습.** 사례 하나를 골라 이 순서로 말해 보세요. "증상은 ○○였고, 가설을 세 가지 세웠습니다. 80번이 열려 있는데 22번만 안 되는 점으로 ○○를 기각했고, 내 공인 IP와 보안 그룹 소스를 비교해서 ○○로 확정했습니다. ○○를 고쳤고 같은 명령으로 성공을 확인했습니다. 재발 방지로 ○○를 체크리스트에 넣었습니다."

## Step 15. 산출물 작성: 다이어그램, README, 트러블슈팅 보고서

**목표.** 서버가 살아 있는 동안 제출물 3종(다이어그램, README, 트러블슈팅 보고서)을 완성한다. 네 번째인 정리 체크리스트는 Step 16에서 삭제하며 채웁니다.

**왜 지금 하는가.** 다이어그램을 그리다가 "이 값이 뭐였더라" 싶으면 콘솔에서 바로 다시 볼 수 있습니다. 삭제한 뒤에는 확인할 수 없습니다.

### 15-1. 아키텍처 다이어그램 (`docs/architecture.png`)

**그려야 하는 8가지 (미션 요구 그대로)**

| 요소 | 그림에 쓸 내용 |
| --- | --- |
| 인터넷 / 사용자 | "사용자 / 내 PC" 아이콘 |
| Internet Gateway | `codyssey-igw`, **VPC 테두리에 걸쳐** 그림 |
| VPC | `codyssey-vpc`, `10.0.0.0/16`, 리전 ap-northeast-2 |
| Public Subnet | `codyssey-public-subnet`, `10.0.1.0/24`, ap-northeast-2a |
| Route Table | 작은 메모로 `10.0.0.0/16 → local`, `0.0.0.0/0 → igw` |
| EC2 | `codyssey-web`, Ubuntu + Nginx, 퍼블릭 IP와 프라이빗 IP `10.0.1.x` |
| Security Group | EC2를 감싸는 점선 상자, `80 ← 0.0.0.0/0`, `22 ← 내IP/32` |
| 트래픽 흐름 | 사용자 → IGW → 서브넷 → EC2 화살표, 번호와 `HTTP 80`/`SSH 22` 라벨 |

**포함 관계 (바깥에서 안으로)**: 리전 ⊃ VPC ⊃ 가용 영역 ⊃ 퍼블릭 서브넷 ⊃ EC2(보안 그룹은 EC2를 감싼다). 인터넷 게이트웨이는 서브넷 안이 아니라 **VPC 경계**에 붙이고, 보안 그룹은 서브넷이 아니라 **인스턴스 단위**로 그립니다. 이 두 가지가 가장 흔한 실수입니다.

**따라하기 (draw.io)**

1. 브라우저에서 `app.diagrams.net`(draw.io)을 열고 저장 위치로 `이 기기(Device)` 를 고릅니다. 새 빈 다이어그램을 만듭니다.
2. 왼쪽 도형 패널 하단 `More Shapes` 에서 `AWS` 아이콘 모음을 켜면 VPC, 서브넷, IGW, EC2 아이콘이 나옵니다. 이름이 조금 달라도 `AWS` 로 검색하세요. 아이콘이 번거로우면 둥근 사각형에 이름을 적어도 요구사항은 충족됩니다.
3. 바깥 사각형부터 안쪽으로 그립니다: 리전 → VPC → 서브넷 → EC2 → 보안 그룹 점선.
4. 인터넷 게이트웨이를 VPC 테두리에 겹쳐 놓고, 그 바깥에 사용자 아이콘을 둡니다.
5. 화살표로 `사용자 → IGW → EC2` 를 연결하고 ①②③ 번호와 라벨을 붙입니다.
   - ① `HTTP 80 / SSH 22` 요청이 IGW로 들어옴
   - ② IGW가 퍼블릭 IP를 프라이빗 IP로 바꿔 VPC로 전달
   - ③ 보안 그룹이 허용 여부를 검사 → EC2의 Nginx가 응답 (응답은 같은 길로 반대로)
6. `File → Export as → PNG` 로 내보냅니다. 투명 배경은 끄고 배율은 200% 정도로 하면 글자가 또렷합니다. 파일명 `architecture.png` 를 `docs/` 에 저장합니다.
7. 나중에 고칠 수 있도록 원본(`File → Save as`, `architecture.drawio`)도 `docs/` 에 같이 둡니다. (제출 필수는 아닙니다.)

**확인 (그린 뒤 위 8가지 표를 위에서부터 하나씩 눈으로 체크)**

- [ ] 8가지 요소가 모두 그려져 있다
- [ ] IGW가 VPC 경계에 있고, 보안 그룹이 EC2를 감싼다
- [ ] 화살표에 방향과 순서 번호, 포트 라벨이 있다
- [ ] CIDR과 가용 영역 표기가 서버 실제 값과 같다

### 15-2. README.md

미션 규격은 "선택한 방식(A/B)과 접속 정보를 README에 기재하고, 접속 결과 스크린샷 1장 이상"입니다. 아래 틀에서 `<…>` 와 `____` 부분만 본인 값과 본인 말로 채웁니다.

```markdown
# AWS 웹 서비스 외부 공개 실습 (Codyssey)

## 1. 개요
서울 리전(ap-northeast-2)에 VPC, 퍼블릭 서브넷, 인터넷 게이트웨이, EC2(Ubuntu + Nginx)를 구성해 웹 서비스를 외부에 공개했다. 실습 후 모든 리소스를 삭제했다.

## 2. 아키텍처
![architecture](docs/architecture.png)

| 리소스 | 값 |
| --- | --- |
| VPC | codyssey-vpc (10.0.0.0/16) |
| Public Subnet | codyssey-public-subnet (10.0.1.0/24, ap-northeast-2a) |
| Internet Gateway | codyssey-igw (VPC에 Attached) |
| Route Table | codyssey-public-rt: 0.0.0.0/0 → codyssey-igw, 서브넷에 명시적 연결 |
| EC2 | codyssey-web, t3.micro, Ubuntu LTS, EBS 8GiB gp3 |
| Security Group | 인바운드 80 ← 0.0.0.0/0, 22 ← 내IP/32 (아웃바운드는 기본값 유지) |

## 3. 외부 접속 검증
- 선택한 방식: **(B) GET /health**   <- A 또는 B 중 하나만 남긴다
- 접속 정보: http://<퍼블릭IP>/health (실습 후 리소스를 삭제하여 현재는 접속되지 않음)
- 응답: HTTP/1.1 200 OK, 본문 OK

![external-access](docs/images/10-external-access.png)

- 서버 내부 확인: curl -I http://localhost → 200 OK
  ![localhost](docs/images/09-localhost-200.png)
- 아웃바운드 확인: curl -sI https://example.com → 200
  ![outbound](docs/images/08-ssh-outbound.png)

## 4. 보안 설정 요약
- 보안 그룹: 필요한 포트(80, 22)만 허용, 22는 내 IP/32 로 제한, 인바운드에 0.0.0.0/0 전체 포트 허용 규칙 없음
  ![sg](docs/images/06-sg-inbound.png)
- IAM: 실습 전용 IAM 사용자 1개, EC2/VPC 범위의 사용자 정의 정책, AdministratorAccess 및 S3/RDS 권한 없음, 액세스 키 미생성
  ![iam](docs/images/01-iam-user-policy.png) ![s3-denied](docs/images/12-iam-s3-denied.png)
- 루트 계정은 IAM 사용자를 만들 때 1회만 사용했고, 이후 모든 작업은 IAM 사용자로 했다.

## 5. 문서
- 트러블슈팅 보고서: docs/troubleshooting.md
- 리소스 정리 체크리스트: docs/cleanup-checklist.md

## 6. 배운 점
(본인 말로 3~5줄. 예: 가장 많이 틀린 곳 / timed out 과 refused 의 차이 / 다음에는 다르게 할 점)
```

**"배운 점"은 반드시 본인 말로** 씁니다. 동료 평가에서 가장 먼저 읽히는 곳이고, 같은 말을 소리 내어 설명할 수 있어야 하기 때문입니다.

### 15-3. 트러블슈팅 보고서 (`docs/troubleshooting.md`)

미션 규격은 "최소 1건, 증상 → 가설 → 검증 → 조치 → 결과 → 재발방지"입니다. Step 14의 메모와 스크린샷을 아래 틀에 옮깁니다.

```markdown
# 트러블슈팅 보고서

## 사례 1. SSH 접속이 timed out 으로 실패

| 항목 | 내용 |
| --- | --- |
| 증상 | (시각, 실행한 명령, 오류 메시지 그대로) ![before](images/13-ts1-before.png) |
| 원인 가설 | ① ... ② ... ③ ... |
| 검증 방법 | ① ...를 확인 → 결과 ... → **기각** / ② ... → **기각** / ③ ... → **확정** ![evidence](images/13b-ts1-evidence.png) |
| 조치 내용 | 변경 전 `___` → 변경 후 `___` (그 외에는 바꾸지 않음) |
| 결과 | 같은 명령으로 재확인 → 성공 ![after](images/14-ts1-after.png) |
| 재발 방지 | (체크리스트·순서·습관 중 무엇을 바꿀지) |

## 사례 2. 서버 안은 200 인데 외부는 timeout

(같은 표를 반복. 스크린샷은 15-ts2-before, 15b-ts2-evidence, 16-ts2-after)
```

**좋은 보고서의 조건 세 가지**

1. 증상 칸에 오류 메시지를 **그대로** 적는다. "접속이 안 됐다"는 증상이 아니라 감상입니다.
2. 검증 칸에 **기각한 가설과 그 근거**가 남아 있다. 가설이 하나뿐이거나 근거 없이 "원인은 보안 그룹"이라고 쓰면 추측처럼 읽힙니다.
3. 조치 칸이 "변경 전 값 → 변경 후 값"이고 한 가지만 바꿨다.

### 15-4. 저장소 구조 점검과 기록

```text
.
├─ README.md
├─ .gitignore
└─ docs/
   ├─ architecture.png
   ├─ architecture.drawio     (선택)
   ├─ troubleshooting.md
   ├─ cleanup-checklist.md    (Step 16에서 작성)
   └─ images/
```

```bash
git add README.md docs
git commit -m "docs: add diagram, README and troubleshooting report"
```

**설명 연습.** README의 "배운 점"을 보지 않고 1분 안에 말해 보세요. 막히는 부분이 그 문장을 다시 쓸 곳입니다.

그림과 문서를 만든 뒤 이미지나 `.md` 파일을 이 대화에 올려 주시면, 위 체크 항목에 맞는지 검토해 드립니다.

## Step 16. 리소스 정리와 체크리스트

**목표.** 만든 리소스를 전부 지우고, 각 목록 화면에서 "없음"을 눈으로 확인해 스크린샷으로 남기고, `docs/cleanup-checklist.md` 를 작성한다.

**왜 하는가.** 과금 방지는 미션의 필수 요구사항입니다. 켜 둔 EC2, 남은 EBS 볼륨, 해제하지 않은 공인 IP가 청구서의 대표 원인입니다. 그리고 정리의 끝은 삭제 버튼을 누른 순간이 아니라 **목록이 비어 있는 것을 확인한 순간**입니다.

**삭제 전 마지막 확인.** 삭제하면 되돌릴 수 없고 증빙도 다시 만들 수 없습니다.

- [ ] Step 13의 스크린샷 01\~12가 모두 `docs/images/` 에 있다
- [ ] 다이어그램, README, 트러블슈팅 보고서가 완성되었다
- [ ] README의 퍼블릭 IP와 스크린샷의 IP가 같다

### 삭제 순서와 이유

만든 순서의 **반대**로, 다른 리소스가 기대고 있는 쪽부터 지웁니다. 기대는 쪽이 남아 있으면 받쳐 주는 쪽은 삭제가 거부됩니다(`DependencyViolation`).

**1. EC2 인스턴스 종료 (Terminate)**

EC2 → `인스턴스` → `codyssey-web` 선택 → `인스턴스 상태` → `인스턴스 종료(Terminate instance)` → 확인. 상태가 `종료 중(shutting-down)` → `종료됨(terminated)` 이 될 때까지 기다립니다(몇 분). 종료된 인스턴스는 한동안 목록에 흐리게 남았다가 사라집니다. **Stop이 아니라 Terminate** 입니다.

**스크린샷.** `17-cleanup-ec2.png` — 상태 `종료됨`.

**2. EBS 볼륨 확인**

EC2 → `볼륨(Volumes)`. 루트 볼륨은 인스턴스 종료 시 함께 삭제되도록 되어 있으므로 목록이 비어 있어야 합니다. `사용 가능(available)` 상태로 남은 볼륨이 있으면 선택해 삭제합니다.

**스크린샷.** `18-cleanup-volumes.png` — 내가 만든 볼륨이 없는 목록.

**3. 탄력적 IP(Elastic IP) 확인**

EC2 → `탄력적 IP(Elastic IPs)`. 이 실습에서는 만들지 않았으므로 0건이어야 합니다. 있다면 연결 해제 후 `탄력적 IP 주소 릴리스(Release)` 합니다. 인스턴스를 종료해도 탄력적 IP는 계정에 남아 계속 과금됩니다.

**스크린샷.** `19-cleanup-eip.png`

**4. 보안 그룹 삭제**

`codyssey-web-sg` 선택 → `작업` → `보안 그룹 삭제`. 인스턴스가 아직 종료 중이면 `DependencyViolation` 이 나니 `terminated` 를 확인하고 다시 시도합니다. (기본 보안 그룹은 따로 못 지우고 VPC와 함께 사라집니다.)

**5. 서브넷 삭제**

VPC 콘솔 → `서브넷` → `codyssey-public-subnet` 삭제.

**6. 라우트 테이블 삭제**

`codyssey-public-rt` 삭제. 서브넷 연결이 남아 있다는 오류가 나면 `서브넷 연결 편집` 에서 연결을 해제한 뒤 삭제합니다. (메인 라우트 테이블은 VPC를 지울 때 함께 사라집니다.)

**7. 인터넷 게이트웨이: 분리 후 삭제 (순서 고정)**

`codyssey-igw` → `작업` → `VPC에서 분리(Detach from VPC)` → 상태가 `Detached` 가 되면 다시 `작업` → `인터넷 게이트웨이 삭제`. 분리 시 `mapped public address` 오류가 나면 퍼블릭 IP를 쓰는 리소스(인스턴스)가 남아 있다는 뜻이니 1번이 끝났는지 확인합니다.

**스크린샷.** `20-cleanup-igw.png` — 목록에 `codyssey-igw` 가 없다. (기본 VPC에 붙은 AWS 기본 IGW는 원래 있던 것이라 남아 있어도 정상입니다.)

**8. VPC 삭제**

`codyssey-vpc` → `작업` → `VPC 삭제`. 확인 창에 함께 삭제될 항목(메인 라우트 테이블, 기본 보안 그룹, 기본 NACL 등)이 보입니다. 삭제를 확정합니다. 기본 VPC(172.31.0.0/16)는 **절대 삭제하지 않습니다.**

**스크린샷.** `21-cleanup-vpc.png` — VPC 목록에 `codyssey-vpc` 가 없다.

**9. 키 페어 삭제와 로컬 정리**

EC2 → `키 페어` → `codyssey-key` 삭제. 내 PC의 `.ssh\codyssey-key.pem` 도 더 쓸 일이 없으면 삭제합니다. 같은 IP를 나중에 다른 서버가 받으면 SSH가 `REMOTE HOST IDENTIFICATION HAS CHANGED` 경고를 낼 수 있으니, 선택적으로 `ssh-keygen -R <퍼블릭IP>` 로 저장된 지문을 지워 둡니다.

**10. 서울 외 리전 훑어보기**

실수로 다른 리전에 만든 리소스는 서울 화면에 보이지 않습니다. 콘솔 우측 상단 리전을 바꿔 가며 EC2의 인스턴스, 볼륨, 탄력적 IP가 0건인지 몇 곳(버지니아 `us-east-1` 같은 기본 리전 포함)을 훑어봅니다. 이 사용자는 조회 권한이 리전 제한 없이 열려 있어 가능합니다.

### 삭제가 거부될 때

| 증상 | 남아 있는 것 | 해결 |
| --- | --- | --- |
| 보안 그룹 삭제 시 `DependencyViolation` | 아직 종료 중인 인스턴스(네트워크 인터페이스) | `terminated` 를 기다린 뒤 재시도 |
| 서브넷 삭제 거부 | 서브넷 안의 인스턴스 또는 네트워크 인터페이스 | 1번 완료 확인 |
| 라우트 테이블 삭제 거부 | 서브넷 연결이 남음 | 서브넷 연결 해제 |
| IGW 분리 거부 `mapped public address` | 퍼블릭 IP를 쓰는 리소스가 있음 | 인스턴스 종료, 탄력적 IP 해제 |
| VPC 삭제 거부 | 서브넷·IGW·인스턴스 등이 남음 | 오류 메시지가 가리키는 것부터 지움 |

(선택) 일부러 VPC부터 지워 보고 `DependencyViolation` 이 나는 화면을 남기면 트러블슈팅 보고서의 사례 3이 됩니다. 오류가 나도 아무것도 지워지지 않으니 안전합니다.

### 정리 체크리스트 작성 (`docs/cleanup-checklist.md`)

미션 규격은 "EC2, EBS, Elastic IP, Internet Gateway, VPC 정리 완료 근거"입니다. 만들지 않은 항목도 "만들지 않음"이라고 **적어야** 확인한 것으로 읽힙니다.

```markdown
# 리소스 정리 체크리스트

- 정리 일시: 2026-__-__ __:__ (KST)
- 리전: ap-northeast-2 (서울)
- 작업 주체: IAM 사용자 codyssey-lab

| 순서 | 리소스 | 조치 | 완료 | 확인 근거 |
| --- | --- | --- | --- | --- |
| 1 | EC2 인스턴스 (codyssey-web) | Terminate | [x] | 상태 terminated ![ec2](images/17-cleanup-ec2.png) |
| 2 | EBS 볼륨 | 루트 볼륨은 종료 시 삭제, 남은 볼륨 확인 | [x] | 볼륨 목록 0건 ![vol](images/18-cleanup-volumes.png) |
| 3 | Elastic IP | 할당하지 않음, 목록 0건 확인 | [x] | ![eip](images/19-cleanup-eip.png) |
| 4 | 보안 그룹 (codyssey-web-sg) | 삭제 | [x] | 목록에서 사라짐 |
| 5 | 서브넷 / 라우트 테이블 | 삭제 | [x] | 목록에서 사라짐 |
| 6 | Internet Gateway (codyssey-igw) | Detach 후 삭제 | [x] | ![igw](images/20-cleanup-igw.png) |
| 7 | VPC (codyssey-vpc) | 삭제 | [x] | ![vpc](images/21-cleanup-vpc.png) |
| 8 | 키 페어 (codyssey-key) | 삭제 | [x] | 목록에서 사라짐 |
| 9 | NAT Gateway | 만들지 않음 | [x] | 해당 없음 |
| 10 | ELB/ALB | 만들지 않음 | [x] | 해당 없음 |
| 11 | RDS | 만들지 않음 | [x] | 해당 없음 |
| 12 | Billing (권장) | 정리 다음 날 과금 항목 확인 | [ ] | 선택 (스크린샷 또는 리소스 목록) |
```

**Billing 확인은 선택입니다.** IAM 사용자는 기본적으로 결제 화면에 접근할 수 없으니, 미션 문구대로 "리소스 목록 스크린샷"으로 대체해도 됩니다. 비용 데이터는 몇 시간에서 하루 늦게 반영되므로, 확인하려면 정리 다음 날 보세요. 예상 밖 요금이 보이면 Cost Explorer에서 서비스별 사용 유형을 나눠 봅니다(`PublicIPv4`, `EBS` 같은 이름에 원인이 드러납니다).

**IAM 사용자와 정책은 맨 마지막에.** 리소스를 지우는 데 이 사용자가 필요하므로 모든 삭제와 스크린샷이 끝난 뒤, 다시 쓸 계획이 없을 때만 지웁니다. IAM 사용자와 정책 자체는 요금이 없습니다.

```bash
git add docs
git commit -m "docs: add cleanup checklist and cleanup evidence"
```

**설명 연습.** "정리는 왜 이 순서인가요?" → 의존 관계 때문입니다. 서버(인스턴스)를 먼저 종료해야 보안 그룹과 서브넷이 지워지고, 게이트웨이는 VPC에서 분리해야 삭제되며, 마지막에 VPC를 지웁니다. 과금 위험이 큰 EC2, EBS, Elastic IP를 가장 먼저 확인합니다.

## 최종 제출 점검과 설명 연습

### 제출물 4종 규격 점검

| 제출물 | 최소 규격 | 점검 |
| --- | --- | --- |
| 아키텍처 다이어그램 | `docs/architecture.png` 또는 `.pdf`, VPC·Subnet·IGW·EC2·Security Group·외부→서비스 트래픽 흐름 | \[ \] 파일이 있고 8요소가 모두 있다 |
| 외부 접속 증빙 | 선택한 방식(A/B)과 접속 정보(URL 또는 IP)를 `README.md` 에 기재 + 접속 결과 스크린샷 1장 이상 | \[ \] 방식이 한 가지로 분명히 적혀 있다 \[ \] 스크린샷의 IP와 README의 IP가 같다 |
| 트러블슈팅 보고서 | `docs/troubleshooting.md` 또는 `.pdf`, 1건 이상, 증상→가설→검증→조치→결과→재발방지 | \[ \] 여섯 칸이 모두 채워졌다 \[ \] 기각한 가설과 근거가 있다 |
| 정리 체크리스트 | `docs/cleanup-checklist.md` (+ 선택 스크린샷) | \[ \] EC2, EBS, Elastic IP, IGW, VPC 근거가 있다 |

### 기능 요구사항 최종 점검

각 줄 옆에 근거 파일이 있어야 "충족"입니다.

**네트워크**

- [ ] VPC 1개 (`02`)
- [ ] Public Subnet 1개 (`03`)
- [ ] IGW를 VPC에 연결 (`04`)
- [ ] 라우트 테이블에 `0.0.0.0/0 → IGW` (`05`)
- [ ] 인스턴스에서 `curl https://example.com` 성공 (`08`)

**컴퓨트와 웹 서버**

- [ ] Public Subnet에 EC2 1대 (`07`)
- [ ] SSH 접속 (`08`)
- [ ] Nginx 설치·실행 상태 (`09`)
- [ ] `curl http://localhost` 200 (`09`)

**보안 그룹**

- [ ] 필요한 포트(80, 22)만 허용 (`06`)
- [ ] 80은 0.0.0.0/0 허용 (`06`)
- [ ] 22는 내 IP/32 에서만 (`06`)
- [ ] 인바운드에 0.0.0.0/0 전체 포트 허용 없음 (`06`)

**IAM**

- [ ] IAM 사용자 1개 사용, 루트로는 실습하지 않음 (`01`, README 문구)
- [ ] EC2/VPC 범위의 권한, S3/RDS 권한 없음 (`01`, `12`)
- [ ] AdministratorAccess 없음 (`01`)

**외부 접속·운영**

- [ ] 방식 A 또는 B 하나를 README에 명시 (`10`)
- [ ] 모든 리소스가 서울 리전 (스크린샷 우측 상단)
- [ ] 정리 완료 (`17`\~`21`)

**제약**

- [ ] 프리티어 범위의 micro 인스턴스 1대 (`07`)
- [ ] EBS 8\~10GiB (`07`)
- [ ] 키 페어 1개

### 저장소 위생 점검

- [ ] `.pem` 파일, 액세스 키가 저장소에 없다 (`git status`, `git log` 로 확인)
- [ ] 스크린샷에 계정 ID·이메일이 보이지 않는다
- [ ] `.gitignore` 에 `*.pem` 이 있다
- [ ] README의 이미지 링크가 모두 열린다 (미리보기 또는 GitHub에서 확인)

### 설명 연습: 소리 내어 말하기

평가는 "만들었는가"보다 "설명할 수 있는가"에 가깝습니다. 아래 다섯 질문은 미션의 학습 목표 다섯 가지와 1:1로 대응합니다. **먼저 답을 가리고 소리 내어 1분씩** 답해 보고, 막히는 질문의 Step으로 돌아가세요. 모범 답안을 외우지 말고 본인 말로 바꿔 말하는 연습용입니다.

**Q1. VPC, 서브넷, 라우트 테이블, 인터넷 게이트웨이의 역할과 트래픽 흐름을 설명해 보세요.**

VPC는 AWS 안에 만든 나만의 격리된 네트워크이고 10.0.0.0/16 범위를 줬습니다. 서브넷은 VPC를 나눈 구역으로 가용 영역 하나에 속합니다. 라우트 테이블은 목적지별로 길을 알려 주는 표이고, 인터넷 게이트웨이는 VPC와 인터넷 사이의 문입니다. 사용자의 요청은 게이트웨이로 들어와 퍼블릭 IP가 서버의 사설 IP로 바뀌고, 서브넷으로 전달돼 보안 그룹 검사를 통과한 뒤 EC2의 Nginx에 도달하고, 응답은 같은 길로 돌아갑니다.

**Q2. 보안 그룹과 IAM은 어떻게 다른가요? 최소 권한은 왜, 어떻게 적용했나요?**

보안 그룹은 서버로 오가는 네트워크 트래픽을 IP와 포트로 거르는 방화벽이고, IAM은 AWS에서 누가 어떤 관리 작업을 할 수 있는지 정하는 권한 체계입니다. 보안 그룹이 막으면 접속이 시간 초과되고 IAM이 막으면 `AccessDenied` 류의 오류가 납니다. 최소 권한은 유출이나 실수가 생겨도 피해 범위를 그 권한만큼으로 묶기 위한 원칙이라, EC2/VPC 작업만 허용하고 S3·RDS와 관리자 권한은 주지 않았으며 서울 리전으로 제한했습니다.

**Q3. 외부 요청이 EC2의 웹 서버까지 오려면 어떤 설정이 필요한가요?**

IGW가 VPC에 연결되어 있고 서브넷 라우트 테이블에 `0.0.0.0/0 → IGW` 가 있어야 하고, 인스턴스에 퍼블릭 IP가 있어야 하고, 보안 그룹이 80번 인바운드를 허용해야 하고, 서버 안에서 Nginx가 80번을 듣고 있어야 합니다. 하나라도 빠지면 접속이 안 됩니다.

**Q4. 오류가 났을 때 어떻게 원인을 찾았나요?** (본인의 사례로)

증상의 메시지를 그대로 기록하고, 가설을 여러 개 세운 뒤, 각 가설을 확인할 증거를 정해 하나씩 기각하고, 확정된 원인만 한 가지 고쳤습니다. 같은 방법으로 다시 확인했고, 재발 방지를 체크리스트에 넣었습니다. (사례 2의 "80은 안 되는데 SSH는 되니까 길은 정상" 같은 판단 근거를 넣어 말하세요.)

**Q5. 과금이 생기는 대표 요인과 정리 순서는요?**

실행 중인 EC2, 남은 EBS 볼륨, 공인 IPv4와 해제하지 않은 Elastic IP, NAT Gateway, 로드 밸런서, RDS가 대표적입니다. 정리는 만든 순서의 반대로, 인스턴스 종료 → 볼륨·Elastic IP 확인 → 보안 그룹 → 서브넷 → 라우트 테이블 → 게이트웨이 분리와 삭제 → VPC 삭제입니다. 의존하는 리소스가 남아 있으면 삭제가 거부되기 때문입니다.

### 꼬리 질문 8개 (자가 진단)

| 질문 | 정답 요지 |
| --- | --- |
| /24 서브넷에서 실제로 쓸 수 있는 IP는 몇 개? | 256 − AWS 예약 5 = 251 |
| `timed out` 과 `Connection refused` 의 차이는? | timed out = 서버에 닿기 전에 버려짐(보안 그룹·라우팅·퍼블릭 IP), refused = 서버에는 닿았지만 듣는 프로그램이 없음 |
| 라우트 테이블에 IGW 경로를 넣었는데 서브넷이 인터넷에 안 열린다. 확인할 것은? | 서브넷이 그 라우트 테이블에 명시적으로 연결되어 있는지 |
| EC2 안에서 `ip addr` 에 퍼블릭 IP가 안 보인다. 오류인가? | 정상. 게이트웨이가 퍼블릭 IP와 사설 IP를 1:1로 변환해 주기 때문 |
| Stop 만 하고 방치하면 어떤 요금이 나오나? | EBS 볼륨 요금은 계속 나옴. 자동 퍼블릭 IP는 바뀜 |
| Nginx가 `127.0.0.1:80` 만 듣고 있으면? | 서버 자기 자신만 접속 가능, 밖에서는 안 열림 |
| ping이 안 되는데 웹은 된다. 이유는? | 보안 그룹에 ICMP 규칙이 없음. TCP 80과 ICMP는 따로 연다 |
| 서버 1대, 가용 영역 1개 구성의 약점은? | 단일 장애 지점. 실서비스는 여러 가용 영역에 서버를 나누고 로드 밸런서로 묶는다 |

## 부록. 빠른 진단표, 명령어 모음, 보너스, 출처

### 막혔을 때: 증상 → 첫 번째로 볼 곳

원칙은 하나입니다. **메시지를 읽고, 가설을 세우고, 한 번에 하나만 바꿉니다.**

| 증상 | 먼저 볼 곳 |
| --- | --- |
| SSH `Connection timed out` | 보안 그룹 22번 소스 vs 내 현재 공인 IP(`checkip`), 입력한 IP, 라우트·IGW |
| SSH `Permission denied (publickey)` | 사용자 이름 `ubuntu`, 키 파일 경로와 키 페어 |
| SSH `UNPROTECTED PRIVATE KEY FILE` | `icacls`(Windows) / `chmod 400` |
| 브라우저가 오래 로딩하다 실패 | 보안 그룹 80번, `http://` 로 접속했는지, IP 오타 |
| `Connection refused` | Nginx 실행 여부 (`systemctl`, `ss -tlnp`) |
| `/health` 가 404 | `location = /health` 오타·위치, `nginx -t`, `reload` |
| 서버 안에서 `curl https://example.com` 실패 | 라우트 테이블, IGW Attached, 서브넷 연결, 인스턴스 퍼블릭 IP |
| `apt update` 가 멈춤 | 위와 같은 아웃바운드 문제 |
| 콘솔에서 `UnauthorizedOperation` | 메시지 속 `ec2:...` 작업 이름을 정책에 추가 |
| 만든 리소스가 목록에 안 보임 | 우측 상단 리전이 서울인지 |
| 삭제 시 `DependencyViolation` | Step 16의 삭제 순서, 남은 의존 리소스 |
| `REMOTE HOST IDENTIFICATION HAS CHANGED` | 같은 IP에 다른 서버. 내 서버가 맞는지 확인 후 `ssh-keygen -R <IP>` |
| 어제 되던 접속이 오늘 안 됨 | 내 공인 IP 변경, 또는 Stop/Start 로 서버의 퍼블릭 IP 변경 |

### 명령어 모음

| 위치 | 명령 | 용도 |
| --- | --- | --- |
| 내 PC | `curl.exe https://checkip.amazonaws.com` | 내 현재 공인 IP (Mac/Linux는 `curl`) |
| 내 PC | `ssh -i <키> ubuntu@<IP>` | 서버 접속 |
| 내 PC | `curl.exe -i http://<IP>/health` | 외부 접속 검증 (응답 헤더 포함) |
| 내 PC | `curl.exe -v --max-time 10 http://<IP>/` | 연결 과정 자세히, 10초 제한 |
| 서버 | `ip addr` | 사설 IP 확인 (퍼블릭 IP는 안 보임) |
| 서버 | `curl -I http://localhost` | 서버 안 응답 확인 |
| 서버 | `sudo ss -tlnp` | 어떤 포트를 누가 듣는지 |
| 서버 | `systemctl status nginx --no-pager` | Nginx 상태 |
| 서버 | `sudo nginx -t` | 설정 문법 검사 (reload 전에 항상) |
| 서버 | `sudo systemctl reload nginx` | 설정 적용 |
| 서버 | `sudo tail -n 20 /var/log/nginx/access.log` | 요청이 도달했는지 |
| 서버 | `sudo tail -n 20 /var/log/nginx/error.log` | 설정·권한 오류 |
| 서버 | `sudo journalctl -u nginx --no-pager -n 20` | 서비스가 안 켜지는 이유 |
| 서버 | `sudo ufw status` | OS 방화벽 (`inactive` 가 정상) |

### 보너스 (필수 제출물을 모두 확보하고 커밋한 뒤에만)

보너스는 서버 설정을 더 건드리므로, 정상 상태 스크린샷과 문서를 먼저 확보한 뒤 시작해야 문제가 생겨도 되돌아갈 곳이 있습니다. 보너스를 하려면 정리(Step 16)를 미루어 서버를 더 오래 켜 두게 되니, 그만큼 켜 둔 시간만 과금된다는 점도 기억하세요.

**보너스 1. HTTPS 적용 (Let's Encrypt)**

1. 도메인(보유 또는 무료 서브도메인)의 DNS에 A 레코드를 만들어 서버의 퍼블릭 IP를 가리키게 합니다. `nslookup <도메인>` 으로 IP가 맞게 나오는지 확인합니다. 무료 서브도메인 서비스마다 A 레코드를 지원하는지 먼저 확인하세요.
2. 보안 그룹에 `HTTPS TCP 443 ← 0.0.0.0/0` 을 추가합니다. 필요한 포트만 연다는 원칙은 그대로이고, 80번은 인증서 발급 때 도메인 소유 확인에 쓰이므로 계속 열어 둡니다.
3. 인증서를 발급합니다.

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d <도메인>
```

4. 확인합니다: `curl -I https://<도메인>` 이 200, `sudo certbot renew --dry-run` 이 성공.

주의: 퍼블릭 IP가 바뀌면 DNS와 어긋나 접속과 인증서 발급이 모두 실패하니 Stop/Start 를 하지 않습니다. 반복 시험은 발급 횟수 제한에 걸릴 수 있으므로 `--dry-run` 을 씁니다. 정리할 때 DNS 레코드도 지웁니다. 증빙으로는 `https://` 주소창(자물쇠 표시)과 `curl -I https://…` 결과를 남깁니다.

**보너스 2. Docker 컨테이너로 웹 서비스 배포**

```bash
sudo apt update
sudo apt install -y docker.io
sudo systemctl enable --now docker
sudo usermod -aG docker $USER
```

여기서 SSH를 끊었다가 다시 접속해야 `docker` 그룹이 적용됩니다. 그 뒤:

```bash
sudo systemctl stop nginx
sudo systemctl disable nginx
docker run -d --name web -p 80:80 --restart unless-stopped nginx:alpine
docker ps
curl -I http://localhost
```

- 호스트의 Nginx가 80번을 쓰고 있으면 `port is already allocated` 로 실패하므로 먼저 멈춥니다. `-p 80:80` 은 "서버의 80번으로 온 요청을 컨테이너의 80번으로 넘겨라"입니다.
- 필수 검증: ① 서버 안 `curl http://localhost` 200, ② 외부에서 `http://<퍼블릭IP>` 또는 `/health` 중 하나로 정상 응답. 스크린샷 2장 이상: `docker ps`(STATUS `Up`, PORTS `0.0.0.0:80->80/tcp`)와 외부 접속 결과.
- README에 추가: 이미지명(`nginx:alpine`), 실행 명령, 포트 매핑(`80:80`), 위 스크린샷.
- `/health` 방식을 컨테이너에서도 쓰려면 설정 파일을 마운트해야 합니다(앞서 만든 학습서 12장 참고).
- 루트 볼륨이 8GiB라 이미지를 여러 개 받지 않습니다. 정리는 인스턴스 종료로 컨테이너와 이미지가 함께 사라지지만, 체크리스트에는 평소대로 기록합니다.

### 출처와 확인 시점

2026년 12월 10일에 확인한 공식 자료입니다. 프리티어 정책, 요금, 콘솔 화면은 바뀔 수 있으니 실습 전에 아래 공식 페이지와 내 계정의 Billing 화면을 다시 확인하세요. 콘솔 버튼의 정확한 한국어 이름은 제가 직접 열어 보지 못했으므로, 이름이 다르면 같은 뜻의 항목을 찾으세요.

- [AWS Free Tier FAQs](https://aws.amazon.com/free/free-tier-faqs/): Free 플랜은 가입 후 6개월 또는 크레딧 소진 중 먼저 오는 시점까지
- [Free Tier usage for Amazon EC2](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-free-tier-usage.html): 프리티어 대상 인스턴스 유형(`t3.micro` 포함, `t2.micro` 는 목록에 없음)
- [AWS 공인 IPv4 주소 요금 안내](https://aws.amazon.com/blogs/aws/new-aws-public-ipv4-address-charge-public-ip-insights/): 2024년 2월 1일부터 공인 IPv4 시간당 $0.005
- [EC2 콘솔용 IAM 정책 예시](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/iam-policies-ec2-console.html): 인스턴스 시작 마법사에 필요한 권한(`ec2:RunInstances`, `ec2:CreateTags`, `ssm:GetParameters` 등)
- [AWS Billing: Free Tier 시작하기](https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier.html): 2025년 7월 15일 이후 신규 계정의 크레딧 방식
