# 트러블슈팅 보고서

## 사례: IAM 사용자 목록 조회 시 AccessDenied 발생

### 1. 증상

IAM 사용자 `codyssey-learner`로 AWS 콘솔에서 IAM 사용자 목록을 조회하려고 했을 때 다음 권한 오류가 발생했다.

- 오류 작업: `iam:ListUsers`
- 오류 유형: `AccessDenied`
- 의미: 해당 IAM 사용자에게 IAM 사용자 목록을 조회할 수 있는 권한이 부여되지 않았다.

오류 화면 증빙: `docs/troubleshooting.png`

### 2. 가설

현재 IAM 사용자에게 부여된 정책은 EC2 및 VPC 미션 작업을 중심으로 구성되어 있다. 따라서 IAM 사용자 목록을 조회하는 `iam:ListUsers` 작업이 허용되지 않아 오류가 발생했을 것으로 판단했다.

### 3. 검증

Root 관리 세션에서 `codyssey-learner`에 연결된 정책을 확인했다.

- `CodysseyCloudMissionPolicy`: 서울 리전의 EC2/VPC 작업 권한
- `IAMUserChangePassword`: IAM 사용자 비밀번호 변경 권한

정책 JSON에 `iam:ListUsers` 권한이 포함되어 있지 않은 것을 확인했다. 반면 IAM 사용자로 EC2, VPC, Subnet, Internet Gateway, Route Table, Security Group의 목록과 상세 정보를 조회할 수 있었다.

### 4. 조치

미션 수행에 필요하지 않은 IAM 사용자 목록 조회 권한을 추가하지 않았다. IAM 정책의 관리 및 확인은 별도의 Root 관리 세션에서 수행하고, 일반적인 인프라 실습은 제한된 IAM 사용자로 진행했다.

### 5. 결과

- IAM 사용자 목록 조회는 제한된 상태로 유지했다.
- IAM 사용자로 EC2 및 VPC 관련 리소스를 조회할 수 있음을 확인했다.
- 미션에 불필요한 IAM 관리 권한을 추가하지 않았다.

### 6. 재발 방지

- 작업을 수행하기 전에 필요한 AWS API 작업과 IAM 권한을 확인한다.
- `AccessDenied` 발생 시 오류에 표시된 작업 이름을 기준으로 정책을 점검한다.
- 오류를 해결한다는 이유로 `AdministratorAccess`를 부여하지 않는다.
- 실제 미션에 필요한 권한만 추가하고, 사용하지 않는 권한은 부여하지 않는다.

## 참고 및 한계

이 사례는 네트워크 연결 문제가 아니라 IAM 권한에 의한 접근 제어 사례다. 또한 현재 정책에는 일부 작업에 `Resource: "*"`가 사용되어 있으므로, 서울 리전 조건만으로 완전한 리소스 수준 최소 권한이 보장되는 것은 아니다. 향후 실제 필요한 작업을 기준으로 리소스 범위를 추가로 제한할 수 있는지 검토한다.
