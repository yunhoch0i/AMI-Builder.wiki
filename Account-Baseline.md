### 4) Account Baseline

Account Baseline은 본 ****DevSecOps 아키텍처의 멀티 어카운트 구조에서 모든 계정에 공통으로 적용되는 보안 및 운영 표준 설정입니다. 이 설정은 IaC 기반으로 자동화되며, 각 계정의 안전성과 일관성을 보장합니다.

**[각 계정 기본 구성 요소]**

- S3 버킷: Terraform State 저장소 (각 계정의 리소스의 상태 파일을 저장함)
- DynamoDB 테이블: State Lock 관리 (동시 실행 방지)
- KMS Key: S3 암호화를 위한 고객 관리형 키
- IAM Role & Policy: 최소 권한 원칙 기반 Terraform 실행 권한

**[목적]**

- IaC 기반 인프라 관리 표준화
- 보안 내재화 (암호화, 접근 제어, 감사 로깅)
- 협업 시 충돌 방지 및 변경 이력 관리