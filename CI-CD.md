## 5. CI/CD

- CI/CD 정의 및 사용 목적
    - CI (Continuous Integration)
        - 개발자가 변경한 코드를 지속적으로 통합하여 충돌을 조기에 발견
    - CD (Continuous Deployment)
        - CI 이후의 코드를 자동화된 절차를 통해 운영 환경에 배포
    - 목적
        - 코드 변경 사항을 빠르게 검증하고 배포함으로써 배포 속도 향상
        - 자동화로 사람에 의한 실수 감소
        - 품질 유지 및 관리 효율화
- 사용 도구 및 기술
    - Github Actions
    - AWS Credential → OIDC (코드화 내용도 함께 명시)
    - infracost
    - trivy(tfsec)
- CI/CD 파이프라인 단계 설명
    - **ci.yml**
        - 단계별 설명
            - CI 코드 실행
                - main으로 PR이 날라오면 실행
                - 각 repository에서 사용하는 디렉토리의 경로가 변경되었을 경우에만 실행
                
                [변경된 파일 감지]
                
                - main 브랜치의 코드와 PR날린 코드를 비교해 변경된 파일을 감지
                - 디렉토리명과 IAM Role 키와 매핑
                - 변경된 디렉토리들 중 .tf 파일이 있는 디렉토리만 필터링
                    
                    이때 .tf 파일만 감지하는 이유는 각 repository에는 인프라 리소스 관련 파일 뿐만 아니라 ci.yml이나 템플릿,
                    
                - 변경된 디렉토리명을 matrix 에 담아 배열로 저장
                
                terraform ci 진행
                
                - OIDC를 통한 인증 진행
                - Terraform CLI를 설치
                - 보안스캐너인 tfsec을 설치하여 스캔 진행
                
                → HIGH 이상의 취약점 발견 시, 실행 실패
                
                → LOW와 MEDIUM의 경우, slack으로 알림 전송( 여기서 보완해야함> 단순히 보안 알림 정도면 부족함)
                
                - terraform init을 통한 백엔드 설정 초기화
                - 코드 포맷 및 문법 오류 검사
                - terraform plan을 통해 실제 배포 전 변경사항 확인 가능, 변경사항 적용 전 오류 확인 가능
                - PR comment를 통해 terraform plan 결과와 오류 내용, infracost 비용 분석 결과, drift 발생 시 확인 가능
        - [PR comment] Terraform Plan 결과 출력
            
            테이블에서 Plan의 상태, 실행한 파일의 경로와 시간을 파악할 수 있습니다. 
            
            - Status
                - success: Terraform plan 시 변경사항이 오류 없이 정상적으로 적용될 계획일 때 표시됩니다.
                - failed:  Terraform plan 시 변경사항이 정상적으로 적용되지 않고, 오류가 발생할 때 표시됩니다. 구체적인 오류 내용은 아래의 Plan Error에서 확인할 수 있습니다.
            - Directory: 변경된 인프라 파일 중 plan을 실행한 파일 경로를 표시합니다.
            - Executed At: Terraform plan 명령어가 실행된 날짜와 시간을 표시합니다.

<img width="100%" height="100%" alt="image1" src="https://github.com/user-attachments/assets/08e589a9-9422-452f-a6c6-8158956becc7" />


  1. 리소스 비용이 없는 경우

<img width="100%" height="100%" alt="image2" src="https://github.com/user-attachments/assets/496bb3b6-b694-4917-8634-c65bef07550a" />

  1. 리소스 비용이 나온 경우

<img width="100%" height="100%" alt="image3" src="https://github.com/user-attachments/assets/d2b72e29-ce19-42c4-9f71-4caffbc35f8a" />

- **cd.yml**
    - 단계별 설명
        - main 브랜치에 push 될 때 실행
        - 변경 경로 감지
            - dorny/paths-filter 액션으로 어떤 디렉토리가 변경되었는지 확인
            - 변경이 감지되면 해당 경로들을 matrix 형식으로 정리
            - .terraform 폴더나 modules 하위는 무시하도록 설정
            - 변경된 경로에 .tf 파일이 1개 이상 있어야 적용
        - matrix 기반 반복 실행 (terraform apply)
            - 각 변경 디렉토리에 대해 반복적으로 terraform 적용
            - OIDC 기반으로 각 AWS 계정에 인증 후 적용


