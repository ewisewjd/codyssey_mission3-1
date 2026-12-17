# AWS 리소스 정리 체크리스트

> 2026-12-17 실습 리소스 정리 결과를 기록한다. 체크 표시는 사용자가 AWS 콘솔에서 확인·수행했다고 보고한 항목을 기준으로 한다. 비용은 추후 최종 재확인이 필요하다.

## 1. 정리 전 확인

- [x] README 및 트러블슈팅 보고서 작성 완료
- [x] 아키텍처 다이어그램과 실습 스크린샷이 저장소에 존재함을 확인
- [x] 외부 접속 증빙 확보
- [x] 필요한 설정값과 리소스 식별 정보 기록

## 2. 리소스 정리

- [ ] EC2 인스턴스 `codyssey-web` 최종 상태가 '종료됨'인지 재확인 필요 (종료 요청 후 '종료 중' 상태까지 확인)
- [x] EC2에 연결된 EBS 볼륨 확인: 서울 리전에 볼륨 없음
- [x] Elastic IP 확인: 별도 할당한 Elastic IP 없음 (인스턴스의 자동 할당 퍼블릭 IPv4 사용)
- [x] Network Interface(ENI) 확인: 남은 인터페이스 없음
- [x] Security Group `codyssey-web-sg` 삭제
- [x] Main Route Table은 직접 삭제하지 않고 VPC 삭제 과정에서 정리
- [x] Internet Gateway `codyssey-igw` 분리 및 삭제
- [x] Subnet `codyssey-public-subnet` 삭제
- [x] VPC `codyssey-vpc` 삭제
- [x] 추가 리소스 확인: NAT Gateway 없음
- [x] 로드 밸런서 및 Auto Scaling 그룹: 이번 미션에서 생성하지 않음. IAM 조회 권한 제한으로 콘솔 목록의 별도 확인은 수행하지 않음.

## 3. IAM 및 키 정리

- [x] `codyssey-learner` 사용자 유지 결정
- [x] `CodysseyCloudMissionPolicy` 정책 유지 결정
- [x] AWS 키 페어 `codyssey-key` 삭제
- [x] 강의장 컴퓨터의 로컬 개인 키 파일(`codyssey-key.pem`) 삭제 및 휴지통 비우기

> IAM 사용자와 고객 관리형 정책은 향후 학습에서 재사용할 수 있도록 유지한다. 개인 키 파일은 저장소에 업로드하지 않았다.

## 4. 최종 확인

- [ ] EC2 인스턴스 목록에서 `codyssey-web` 최종 상태가 '종료됨'인지 재확인
- [x] EBS 볼륨 목록에 미사용 실습 볼륨이 없음
- [x] Elastic IP 목록에 별도 할당된 미사용 주소가 없음
- [x] VPC 및 네트워크 구성 리소스 정리 완료
- [x] AWS Billing에서 비용 확인: 현재 표시 금액 **USD 0.02**
- [ ] 비용 집계 지연 가능성을 고려해 며칠 뒤 Billing 재확인
- [ ] 정리 결과 화면 또는 관련 증빙 저장 여부 최종 확인

## 5. 정리 결과 기록

| 항목 | 기록 |
|---|---|
| 정리 일시 | 2026-12-17 |
| 사용 리전 | 서울 (`ap-northeast-2`) |
| EC2 최종 상태 | 종료 요청 후 '종료 중' 확인; '종료됨' 최종 상태 재확인 필요 |
| EBS 잔여 볼륨 | 없음 |
| Elastic IP 잔여 주소 | 별도 할당 없음 |
| ENI 잔여 리소스 | 없음 |
| VPC 관련 잔여 리소스 | 사용자 생성 VPC, 서브넷, IGW, 보안 그룹 삭제 완료; Main Route Table은 VPC 삭제 과정에서 정리 |
| 추가 리소스 | NAT Gateway 없음; 로드 밸런서 및 Auto Scaling 그룹은 미생성 |
| IAM | 사용자와 정책 유지 |
| SSH 키 | AWS 키 페어 및 로컬 개인 키 파일 삭제 |
| Billing 확인 결과 | 현재 표시 금액 USD 0.02; 추후 재확인 필요 |
| 증빙 파일 | 기존 실습 스크린샷 및 README 참조 |

## 6. 추후 확인할 항목

- [ ] EC2 인스턴스 상태가 최종적으로 '종료됨'인지 확인
- [ ] 며칠 뒤 Billing에서 추가 사용량 또는 비용 반영 여부 확인
