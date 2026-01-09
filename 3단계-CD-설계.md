# **1. CD 적용 범위 및 방식 결정**

자동 배포가 적용될 환경 범위와 방식(예: 스테이징 환경은 자동 배포하고, 운영 배포는 승인 후 실행하는 Continuous Delivery 방식 또는 전 과정을 자동화하는 Continuous Deployment 방식)을 결정합니다.

또한, 선택한 배포 전략(예: Blue-Green, Canary, Rolling Update 등)과 그 선택 이유를 서비스 특성과 연계하여 설명합니다.

## CD 도입 배경

---

### 현재 개발 단계에서의 문제점

- 현재 배포 방식은 단일 서버 환경에서 각 서버(Frontend, Backend, AI)를 순차적으로 재배포하는 빅뱅 배포 방식이다. 
기존 방식에서는
    - 특정 Release 단계에서 순차적으로 기존 서버 중단 후 신규 서버 배포 프로세스로 진행되기 때문에 다운타임이 3분 간 발생하는 것
    - 환경변수가 변경되었을 때 수동으로 변경 후 주입을 시켜야 하는 것
    - 배포 담당자가 실수를 하거나 배포할 서버에 문제가 생기는 경우 전체 서버를 또 수동으로 롤백을 해야하는 것
    
    등 다양한 문제가 발생할 수 있다.
    

### CD 도입 목적

- MVP 첫 배포 이후 사용자가 증가하는 상황에서, 단일 서버 환경에서 운영에 대한 문제점들을 해결하고 수동으로 배포하는 과정으로 인한 생산성 저하와 오류 발생 가능성을 저하시키는 것, 또한 피크타임에 배포를 진행하게 되면 다운타임으로 인한 사용자 경험 저하를 방지하고자 한다.

## CD 도구 선택

---

### 해결하고자 하는 목표

- 무중단 배포
    - 기존 빅뱅 배포에서 구성요소(Frontend/Backend/AI)를 순차 재기동하며 발생하던 수 분 단위 다운타임을 줄이기 위해, 배포 시점에 트래픽을 안전하게 전환(또는 점진 전환)할 수 있어야 한다.
- 배포 표준화 및 휴먼 에러 감소
    - 배포 담당자의 수작업(업로드/실행/검증/롤백)에 의존하지 않고, 동일한 절차를 자동으로 수행하여 배포 품질 편차를 줄여야 한다.
- 환경 변수(.env) 변경의 일관된 반영
    - 환경 변수 변경이 필요할 때 수동 수정/주입이 아니라, 보안적으로 관리되는 저장소(Secrets/Parameter Store 등)에서 불러와 배포 과정에서 일관되게 적용할 수 있어야 한다.
    - 변경 이력 추적 및 롤백 가능성이 확보되어야 한다.
- 검증 및 실패 대응(중단/롤백) 내장
    - 배포 후 헬스 체크를 자동 수행하고, 실패 시 즉시 배포를 중단하거나 이전 버전으로 되돌리는 절차를 포함해야 한다.
- 확장 가능한 아키텍처 지원
    - MVP 이후 서버/인스턴스가 확장되는 상황을 전제로, 멀티 인스턴스 환경에서 Rolling/Blue-Green/Canary 등 배포 전략 적용이 가능해야 한다.
    - 배포 결과(오류율/지연/자원 사용량)를 관측할 수 있는 지표/로그 연동이 용이해야 한다.

### CD 도구 선정 기준

1. AWS와의 통합성을 첫 번째로 본다. 가용성을 위한 ALB 사용 및 Auto Scaling Group 사용 시 CD 과정에서 추가로 늘어난 서버에 대응할 수 있어야 한다.
2. 비용을 두 번째로 본다. CD 도구를 사용할 때 라이센스 비용이 없어야 하고 만약 비용이 발생하더라도 팀에서 확보한 AWS 비용(100만원)에 포함될 수 있어야 한다.
3. 서비스 가용성을 위한 무중단 배포 진행 가능 여부를 세 번째로 본다. 기존 빅뱅배포 방식에서 문제되었던 다운타임 문제를 해결하기 위해 무중단 배포가 가능해야 한다.
4. CI 도구(github actions)와의 통합성을 네 번째로 본다. CI 도구에서 트리거를 생성하여 CD 과정까지 자동으로 이어져야 한다.
5. 난이도를 마지막으로 본다. 팀에서 각 개발자들을 위해 CI/CD 파이프라인을 배포와 더불어 빠르게 완성하기 위해 파이프라인을 구축한 이후 발생한 문제점을 빠르게 해결할 수 있어야 한다.

### CD 도구

1. AWS CodeDeploy
2. AWS Elastic Beanstalk
3. Spinnaker
4. Ansible
5. Octopus Deploy
6. github actions

### 결론 및 기대효과

- 설정한 기준(통합성 → 비용 → 무중단 배포 진행 가능 여부 → CI 도구와의 통합성 → 난이도)에 따라
    - Octopus Deploy는 프리티어를 제공하지만 30일 제한이라 제외하였다.
    - Ansible은 오픈소스에 무중단 배포는 가능하지만 AWS에서 지원하는 ELB, ASG와의 통합을 위해선 별도의 설정을 따로 해야한다. 러닝커브와 빠른 구축을 위해 제외하였다.
    - github actions로 배포를 진행할 때도 AWS에서 지원하는 ELB, ASG와의 통합을 별도로 관리해야 하기에 제외하였다.
    - AWS Elastic Beanstalk의 경우에는 PaaS 단위로 제공되어 인프라 운영 자체를 AWS에 맡길 수 있다. 하지만 인프라 아키텍처가 바뀌는 경우 구성한 환경에 종속된 서비스는 모두 영향을 받기에 데이터베이스 스냅샷 저장 등 추가적인 조치가 필요하다. 클라우드 담당 팀원들은 클라우드 인프라 관련 지식이 있고, 아키텍처 수정도 무리 없이 진행 가능하므로 배포 프로세스만 진행하고 무중단 배포 서비스도 지원하는 AWS CodeDeploy가 적합하다.
- 기대 효과
    1. 기존 배포 방식을 통해 발생하던 다운타임을 CodeDeploy를 사용하며 무중단 배포를 도입함으로써 사용자 경험을 향상시킬 수 있다.
    2. 파이프라인을 통해 배포 단계를 획일화함으로써 배포 책임자의 실수로 인한 운영 실수를 줄일 수 있다.
    3. 배포 직후 헬스체크를 훅을 통해 자동화하여 자동 롤백까지 포함하는 구성을 통해 안전하게 배포 과정을 진행할 수 있다.
    4. MVP 이후 서버가 늘어나는 상황에서도 ASG와 배포 그룹 단위로 관리가 되어 배포 책임자의 운영 부담을 줄이고 동일한 배포를 통해 서비스의 가용성을 높일 수 있다.

## CD 설계 설명서

---

- **CD 설계 설명서:** CD 도입에 따른 배포 프로세스 변화, 선택한 배포 전략(Continuous Delivery vs. Continuous Deployment)과 그 기대 효과를 설명한 문서.
    
    (예: “Blue-Green 전략 채택 – 배포 중에도 이전 버전 유지로 무중단 배포 실현, 오류 발생 시 즉시 이전 버전으로 전환 가능” 등)
    

### CD 도입에 따른 배포 프로세스 변화

- 기존 프로세스
    1. Cloud Engineer가 버전관리시스템(github)에 올라온 코드 취합
    2. Release 버전 확인 및 배포 여부 결정
    3. 로컬 PC에서 코드 빌드 후 SFTP/Rsync로 EC2 인스턴스에 전송
    4. 빅뱅배포 프로세스에 따라 기존 서버 중단 및 신규 서버 배포 진행
        
        4-1. 데이터베이스 백업
        
        4-2. 프론트엔드 중단 및 재배포
        
        4-3. 백엔드 중단 및 재배포
        
        4-4. AI 서버 중단 및 재배포
        
- 배포 전략 선택(Continuous Delivery vs. Continuous Deployment)
    - 각각의 서버(Frontend, Backend, AI)는 개발 과정에서 각 개발자들 간 개발 속도에 차이가 발생할 수 있다. 정상적으로 돌아가는 버전을 맞추기 위해 각 개발자가 개발 속도를 조절한다면, 개발 생산성 저하 문제가 발생할 수 있다.
    - 이를 해결하기 위해서는 각 개발자가 개발하는 레포지토리에서 git flow를 통해 개발을 진행하며, 각 서버 별 기능 추가에 따른 서버별 배포 단위가 완성된 경우는 develop 브랜치에서 개발 서버로 Continuous Deployment를 진행한다.
    - 사용자에게 제공되는 배포 서버의 경우 동작하지 않는 기능이 존재하면 사용자 경험 저하로 이어질 수 있기 때문에 배포 책임자가 릴리즈 버전을 맞춰 각 main 브랜치에 Continuous Delivery 방식을 적용하기로 한다.
- 배포 방식 선택(Blue-Green, Canary, Rolling 등)
- 신규 배포 프로세스
- 기대 효과

---

# 2. **CD 파이프라인 설계**

CI 단계의 산출물(예: 빌드 아티팩트)을 운영 서버나 스테이징 환경에 배포하기 위한 **CD 파이프라인의 흐름**을 설계합니다.

예를 들어, 배포 전 단계에서 기존 버전과 신규 버전을 준비하고, 배포 단계에서 FTP나 SSH를 통한 스크립트 실행으로 배포를 진행하며, 검증 단계에서 헬스 체크나 테스트 트래픽 검증을 수행한 후 트래픽을 전환하는 절차를 정의합니다.

또한, 배포 실패 시 자동 또는 수동 롤백 전략과 모니터링 방안을 함께 설계합니다.

## **CD 파이프라인 흐름도**

지속적 배포 파이프라인의 전체 흐름을 순서도 또는 다이어그램으로 표현한 그림. (예: CI 완료 후 스테이징 자동 배포 → 운영 배포 승인 → 배포 검증 및 모니터링 → 문제 발생 시 롤백 등의 과정)

---

# 3. **파이프라인 구성 명세**

설계한 CD 파이프라인의 구현 세부사항과 설정을 명세합니다. 예를 들어, 특정 브랜치나 태그에 따라 CD가 자동으로 트리거되는 조건, 배포 스크립트(FTP/SCP 또는 원격 실행 스크립트)와 환경 구성 파일의 주요 내용을 문서화합니다.

또한, 배포 검증 및 모니터링, 보안(예: 배포 시 시크릿 관리) 등 필요한 고려사항을 포함합니다.

## 배포 스크립트

- Backend, Frontend, AI 레포지토리 CI workflow에 추가
    
    ```yaml
    on:
      pull_request:
        branches: [dev, main]
          types: [closed]
    
    jobs:
      deploy:
        if: github.event.pull_request.merged == true
        env:
          ENV_PATH: .env
          BRANCH_NAME: github.ref_name
        environment: production
        runs-on: ubuntu-24.04
        steps:
          - name: Checkout Branch
            uses: actions/checkout@v3
            
          - name: Make Config dir
            run: mkdir -p config
          
          - name: Create .env file
            run: |
                touch ${{ env.ENV_PATH }}
                echo DOMAIN_FIR=${{ secrets.DOMAIN_FIR }} >> ${{ env.ENV_PATH }}
                echo SOCKET_PORT_${{ env.BRANCH_NAME }}=${{ secrets.SOCKET_PORT_PROD }} >> ${{ env.ENV_PATH }}
          
          - name: Zip project files
            run: zip -r ./$GITHUB_SHA.zip
          
          - name: Access to AWS
            uses: aws-actions/configure-aws-credentials/@v2
            with:
              aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
              aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
              aws-region: ap-northeast-2
          
          - name: Upload to S3
            run: aws s3 cp --region ap-northeast-2 ./$GITHUB_SHA.zip s3://${{ secrets.S3_BUCKET_NAME }}/${{ env.S3_BUCKET_DIR_NAME }}/$GITHUB_SHA.zip
             
          - name: Deploy to EC2
            run: aws deploy create-deployment \
                --application-name backend \
                --deployment-config-name CodeDeployDefault.AllAtOnce \
                --deployment-group-name ${{ env.DEPLOYMENT_GROUP_NAME }} \
                --s3-location bucket=${{ secrets.BUCKET_NAME }},bundleType=zip,key=${{ env.BUCKET_DIR_NAME }}/$GITHUB_SHA.zip
    ```
    
## CodeDeploy 세팅
[ 사진 추가 예정 ]
- Backend - appspec.yml
- Frontend - appspec.yml
- AI - appspec.yml

## 설정 파일

## 배포 검증

검증/모니터링 단계의 설정

## 모니터링

검증/모니터링 단계의 설정

## 보안

## 롤백 조건 및 방법

## 배포 전후 응답시간 또는 오류율 변화 그래프

## 프로덕션 배포 시나리오

한 번의 커밋으로 프로덕션까지 배포되는 과정을 설명한 시나리오 등.