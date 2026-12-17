# AWS 클라우드 미션 3-1: 내가 만든 웹사이트를 인터넷에 올리기

## 1. 미션 목표

AWS에서 VPC 기반 네트워크를 직접 구성하고, EC2 인스턴스에 웹 서버를 배포하여 인터넷 사용자가 접속할 수 있는 환경을 구축한다.

이번 실습에서는 다음 항목을 수행했다.

- 서울 리전(`ap-northeast-2`)에 사용자 정의 VPC와 Public Subnet 구성
- Internet Gateway 및 Route Table을 이용한 인터넷 경로 구성
- Security Group을 통한 HTTP/SSH 접근 제어
- IAM 사용자 기반의 AWS 리소스 관리
- Ubuntu EC2 인스턴스에 Nginx 설치 및 실행
- 인스턴스 내부 및 외부에서 HTTP 응답 검증
- IAM 권한 오류를 확인하고 원인을 분석

## 2. 아키텍처

![AWS 아키텍처](docs/architecture_diagram.png)

### 네트워크 구성

| 구성 요소 | 설정 |
|---|---|
| 리전 | 서울 (`ap-northeast-2`) |
| VPC | `codyssey-vpc` |
| VPC CIDR | `10.0.0.0/16` |
| Subnet | `codyssey-public-subnet` |
| Subnet CIDR | `10.0.1.0/24` |
| Internet Gateway | `codyssey-igw` |
| Route Table | VPC의 Main Route Table 사용 |
| 기본 경로 | `0.0.0.0/0 → Internet Gateway` |

Subnet은 별도 Route Table을 새로 연결하지 않고 VPC의 Main Route Table을 사용하도록 구성했다. 해당 Route Table에는 VPC 내부 통신을 위한 local 경로와 인터넷 통신을 위한 IGW 경로가 존재한다.

### 트래픽 흐름

1. 외부 사용자가 EC2의 퍼블릭 IPv4 주소로 HTTP 요청을 보낸다.
2. Internet Gateway를 통해 VPC로 트래픽이 들어온다.
3. Public Subnet의 Route Table이 인터넷 경로를 제공한다.
4. EC2에 연결된 Security Group이 TCP 80 요청을 허용한다.
5. EC2에서 실행 중인 Nginx가 HTTP 요청에 응답한다.

## 3. EC2 및 웹 서버 구성

| 항목 | 설정 |
|---|---|
| 인스턴스 이름 | `codyssey-web` |
| AMI | Ubuntu Server 24.04 LTS |
| 인스턴스 유형 | `t3.micro` |
| VPC | `codyssey-vpc` |
| Subnet | `codyssey-public-subnet` |
| 퍼블릭 IPv4 자동 할당 | 활성화 |
| 보안 그룹 | `codyssey-web-sg` |
| 키 페어 | `codyssey-key` |
| 루트 볼륨 | 8 GiB gp3 |
| 웹 서버 | Nginx |

SSH 접속은 개인 키 파일을 사용했다. 개인 키(`.pem`)는 로컬 환경에 안전하게 보관하며 GitHub 저장소에 업로드하지 않는다.

## 4. 보안 그룹 및 접근 제어

### Inbound rules

| 유형 | 프로토콜 | 포트 | 소스 | 목적 |
|---|---|---:|---|---|
| HTTP | TCP | 80 | `0.0.0.0/0` | 인터넷 사용자 웹 접속 |
| SSH | TCP | 22 | 개인 공인 IPv4 `/32` | 관리자 SSH 접속 |

SSH 포트는 모든 사용자에게 개방하지 않고 실습자의 공인 IP 주소로 제한했다.

### Outbound rules

실습 중 EC2에서 외부 HTTPS 사이트로 통신할 수 있도록 아웃바운드 트래픽을 허용했다. 실제 통신 여부는 `curl https://example.com`으로 확인했다.

## 5. IAM 권한 구성 및 검증

Root 계정은 초기 IAM 사용자와 정책을 준비하는 부트스트랩 작업에 사용했고, 이후 인프라 구성 및 조회 실습은 IAM 사용자 `codyssey-learner`로 수행했다.

### 적용 정책

- 정책 이름: `CodysseyCloudMissionPolicy`
- 서울 리전(`ap-northeast-2`) 조건 적용
- EC2 및 VPC 미션 수행에 필요한 조회·생성·변경·삭제 관련 작업 권한 포함
- IAM 사용자 목록 조회 등 미션에 불필요한 IAM 관리 권한은 부여하지 않음
- `AdministratorAccess` 미사용

정책의 일부 작업은 `Resource: "*"`로 지정되어 있으므로, 리전 조건은 적용되어 있지만 리소스 ARN까지 세분화한 완전한 최소 권한 정책이라고 단정할 수는 없다. 실제 사용 작업과 오류를 기준으로 권한을 더 좁힐 수 있는지 검토해야 한다.

### 권한 검증

IAM 사용자로 다음 리소스의 목록과 상세 정보를 조회할 수 있음을 확인했다.

- EC2 인스턴스 및 상세 정보
- VPC
- Subnet
- Internet Gateway
- Route Table 및 라우팅 경로
- Security Group 및 인바운드 규칙

## 6. 웹 서버 설치 및 검증

EC2에 SSH 접속한 뒤 패키지 목록을 갱신하고 Nginx를 설치했다.

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl status nginx
```

Nginx 서비스가 `active (running)` 상태임을 확인했다.

### EC2 내부 HTTP 응답 확인

```bash
curl -I http://localhost
```

응답에서 `HTTP/1.1 200 OK`를 확인했다.

### EC2 외부 통신 확인

```bash
curl -I https://example.com
```

외부 HTTPS 요청이 성공하고 HTTP 200 응답을 받는 것을 확인했다.

### 인터넷을 통한 웹 서비스 접속

브라우저에서 다음 주소로 접속해 Nginx 기본 환영 페이지가 표시되는 것을 확인했다.

- 접속 주소: [http://54.180.141.179](http://54.180.141.179)
- 검증 결과: Nginx 기본 페이지 정상 표시

> 참고: 위 퍼블릭 IPv4 주소는 EC2에 자동 할당된 주소다. 인스턴스를 중지 후 시작하거나 리소스를 변경하면 달라질 수 있으며, 리소스 정리 후에는 더 이상 접속할 수 없다.

## 7. 실습 증빙 자료

아래 파일은 저장소의 `docs/` 디렉터리에 보관한다. 최종 제출 전 각 항목이 실제 화면과 일치하는지 확인한다.

| 증빙 | 파일 |
|---|---|
| VPC 구성 | [vpc.png](docs/vpc.png) |
| Subnet 구성 | [subnet.png](docs/subnet.png) |
| Internet Gateway | [igw.png](docs/igw.png) |
| EC2 인스턴스 | [instance.png](docs/instance.png) |
| SSH 접속 | [ssh.png](docs/ssh.png) |
| Nginx 실행 상태 | [nginx.png](docs/nginx.png) |
| EC2 내부 HTTP 응답 | [curl_localhost.png](docs/curl_localhost.png) |
| 외부 HTTPS 통신 | [curl.png](docs/curl.png) |
| 브라우저 외부 접속 | [nginx_ip.png](nginx_ip.png) |
| IAM 권한 오류 | [troubleshooting.png](docs/troubleshooting.png) |

## 8. 트러블슈팅

트러블슈팅의 상세 내용은 [docs/troubleshooting.md](docs/troubleshooting.md)에 별도로 기록했다.

실습 중 IAM 사용자로 IAM 사용자 목록을 조회하려 했을 때 `iam:ListUsers AccessDenied` 오류가 발생했다. 해당 작업에 필요한 권한이 정책에 포함되지 않았음을 확인했고, 미션에 불필요한 IAM 조회 권한을 추가하지 않는 방향으로 대응했다.

## 9. 리소스 정리

실습 종료 시 과금이 발생하지 않도록 EC2 인스턴스와 연결 리소스를 확인하고 정리해야 한다.

정리 대상과 확인 결과는 [docs/cleanup-checklist.md](docs/cleanup-checklist.md)에 기록한다. 현재 이 문서는 정리 전 체크리스트이며, 실제 삭제 및 확인이 끝난 항목만 완료로 표시한다.

## 10. 보안 및 비용 유의사항

- SSH 개인 키(`.pem`), 비밀번호, MFA 코드, AWS 계정 식별 정보는 저장소에 올리지 않는다.
- SSH 인바운드 규칙은 개인 공인 IP의 `/32`로 제한한다.
- Root 계정은 일상적인 리소스 관리에 사용하지 않는다.
- 실습이 끝나면 EC2, EBS, Elastic IP 등 사용 리소스를 확인하고 정리한다.
- NAT Gateway, Load Balancer 등 사용하지 않는 유료 리소스를 생성하지 않는다.
- 실제 과금 여부는 AWS Billing 화면에서 별도로 확인한다.
