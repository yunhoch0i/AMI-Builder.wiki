### **5) Terraform State 관리**

Terraform은 인프라의 실제 상태를 State 파일에 저장하여 변경 사항을 추적합니다.

State 파일은 ‘Source of Truth’ 이므로 안전한 관리가 필수입니다.

**[Remote State 장점]**

- S3
    - 중앙 집중형 저장 방식: 모든 팀원이 동일한 State 파일을 참조하여 환경 불일치 방지
    - 멀티 환경 관리 용이: 계정별로 state를 분리하여 관리 가능
    - 협업 효율성 향상: 로컬 State 공유 불필요
- DynamoDB
    - State Lock: 동시 실행으로 인한 충돌 및 데이터 손상 방지

**[예시 Backend 설정]**
```hcl
# identity 계정의 state를 저장하는 S3 버킷의 baceknd 설정 
terraform {
  backend "s3" {
    bucket         = "cloudfence-identity-state"
    key            = "prod/terraform.tfstate"
    region         = "ap-northeast-2"
    dynamodb_table = "terraform-lock"
    encrypt        = true
  }
}
```