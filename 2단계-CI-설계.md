# **1. CI 도구 선택 및 필요성**

## 서비스 개발 프로세스 개요


### 서비스 성격

**AI 명함 생성과 사용자 리뷰를 결합한 디지털 명함 서비스**
주요 사용자는 **명함을 등록·공유하고 다른 사용자의 정보를 탐색**하며, 서비스 특성상 조회·검색 트래픽 비중이 높고, 일부 기능에서 AI 처리(OCR, 명함 생성, 사용자 정보 요약 등)로 인한 고비용 연산이 발생한다.  
또한 사용자 간 소통을 위한 채팅 기능이 포함되어 있어, **기능별 사용 패턴과 트래픽 특성이 상이할 수 있음을 고려한 개발·운영이 중요한 서비스**이다.

<br>
<br>

### 개발 및 협업 방식
**1. Git Flow**
![03_Release_branches](https://github.com/user-attachments/assets/c8a040ed-baee-4c90-9203-774b4cc3a938)


- 영구 브랜치(main)와 보조 브랜치(feature, release, hotfix 등)
- dev 브랜치에 우선 통합하고 main은 배포용으로만 사용
- 배포 버전에 대한 엄격한 관리가 가능
- 브랜치가 많아져서 관리가 어려울 수 있다.

<br>

**2. Github Flow**
- git flow와 비슷하지만 main(default branch)에 바로 머지한다는 점이 다름
- feature 브랜치를 배포 가능한 단위 기준으로 완성한다.
- 단순한 CI 구조를 가지고 빠른 배포가 가능하다.

<br>

**3. Gitlab Flow**
- main 브랜치에서 배포하는 것이 아닌, 배포 단계에서 여러 브랜치를 나눠 릴리즈 단계를 승격시키는 방법
  <br> ex) main, staging, production 등  
- 각 브랜치에 맞는 CI/CD 파이프라인을 통해 github flow보다 정교한 배포 시나리오 구성 가능

<br>

**결론**

dev 서버를 따로 둘 예정이므로 dev 브랜치에서 dev 서버로 배포하고, main 브랜치에서는 prod 서버로 배포하기 위해 git flow를 사용하는 것이 합리적이라는 판단

<br>
<br>

## CI 도구/플랫폼 및 선택 이유

### **GitHub Actions**

**장점**

- YAML 기반 설정으로 파이프라인 관리가 직관적
- Push, PR 등 **이벤트 기반으로 동작**하는 CI 구조
- Self-hosted runner 사용 시 비용 효율적인 운영 가능
    - GitHub는 2026.03부터 과금 정책 변경을 발표했으나, 사용자 반발로 현재는 잠정 연기 상태
- Marketplace를 통해 검증된 Action을 활용할 수 있어 **파이프라인 구축이 간편**

<br>

**단점**

- GitHub-hosted runner를 대량 사용 시 비용 부담 발생
- 멀티 레포지토리 구조에서 레포 간 의존 관계가 존재할 경우, 파이프라인을 순차적으로 구성해야 하는 상황에서 설정이 다소 복잡해질 수 있음

<br>

### **Jenkins**

**장점**

- 오픈소스로 라이선스 비용 없음
- 다양한 플러그인을 통해 높은 커스터마이징 자유도 제공

<br>

**단점**

- CI 환경을 직접 구축·운영해야 하는 초기 설정 부담
- 플러그인 수가 많아 유지보수 및 충돌 관리가 까다로움
- Groovy 기반 Pipeline DSL 학습이 필요하여 러닝 커브 존재

<br>

### 결론

GitHub를 레포지토리로 사용하고 있으며, 기존에 GitHub Actions에 대한 사용 경험이 존재한다는 점을 고려하였다. 또한 현재 서비스 규모는 Jenkins를 별도로 구축·운영하며 플러그인 관리에 투입되는 비용과 시간을 감수할 만큼 크지 않다고 판단하였다.

이에 따라 초기 도입 비용과 운영 복잡도를 최소화하면서도, 향후 확장에 유연하게 대응할 수 있는 **GitHub Actions를 CI 도구로 선택**하였다.

<br>
<br>

## 멀티 레포지토리
모노레포 구조에서 발생하는 빌드·CI 비효율을 개선하기 위해 멀티 레포지토리 구조를 도입

**분리 목표**
- 모노레포로 인한 **무거운 체크아웃 및 빌드 비효율 해소**
- 변경 여부와 무관한 **전체 빌드·테스트 실행 문제 개선**
- 컴포넌트별 **독립적인 CI 파이프라인 구성**
- CI 수행 시간 단축 및 개발 피드백 속도 개선

<br>

**결과**
멀티 레포지토리를 통해 변경된 영역만 빌드·테스트


<br>
<br>

## CI 도입의 필요성

### 빅뱅 배포의 한계

- 배포 전 검증 과정이 개발자의 수동 빌드 및 테스트에 의존
- 배포 과정에서 프론트엔드, 백엔드, AI 서버가 순차적으로 중단 및 재기동
- 배포 실패
    - 문제 발생 지점을 즉시 특정하기 어려움
    - 변경 범위가 커 롤백 시 대응 비용 증가
- 서버 확장 시, 배포 작업량이 증가로 배포 및 운영 부담 증가

<br>

### CI 도입의 효과

CI(Continuous Integration) 도입을 통해 코드 변경 시점에 자동으로 검증이 이루어지는 **표준화된 개발·배포 전 검증 흐름을 구축**하여 **자동화 · 독립 배포 · 협업 안정성** **·  배포 안정성** 확보

1. Pull Request/Merge 단위로 빌드·테스트 자동화
    - 자동화된 빌드 · 테스트
    - 충돌 최소화로 협업 환경에 적합한 구조
2. 산출물 관리의 일관성 확보
    - 일관된 빌드 결과물으로 배포 대상 산출물의 추적 및 재현 가능
3. 레포지토리 단위 독립 배포
    - 프론트엔드, 백엔드, AI 서버를 각각 분리된 CI 파이프라인으로 관리
    - 특정 레포지토리 변경 사항만 선택적으로 배포하여 변경 범위 최소화를 통한 배포 리스크 감소

---

<br>
<br>

---
<br>
<br>

# **3. 파이프라인 구성 명세**
본 프로젝트의 CI는 GitHub Actions를 기반으로 구성되었으며, 각 레포지토리별로 독립적인 CI 파이프라인으로 모든 단계는 자동화되어 PR 및 merge 시점에 실행된다.

## 프론트엔드

**환경 변수**

- dev 및 main 브랜치의 역할을 실행 환경(dev/prod)과 일치시키기 위해, 파이프라인 실행 시 브랜치에 따라 서로 다른 환경 변수를 주입
- 이를 통해 배포 환경에 맞는 빌드 결과를 안정적으로 생성

<br>

**테스트**

- 정적 분석(ESLint)과 테스트(Jest)를 빌드 이전 단계에 배치하여 문제를 조기에 감지하도록 설계
- ESLint 단계에서는 error 레벨 규칙 위반 시,  테스트 단계에서는 실패 테스트가 존재할 경우 즉시 파이프라인을 중단
- **테스트 커버리지 목표**
    - 현재 프로젝트는 테스트 커버리지 기준을 CI 파이프라인의 필수 조건으로 설정하지 않고, 테스트/정적분석 도구의 실행 결과를 기준으로 판단
    - 이는 초기 MVP 단계에서 과도한 커버리지 기준으로 인한 개발 속도 저하와 불필요한 수정 비용을 방지하기 위한 선택으로, 서비스가 MVP 단계를 지나 안정화 단계에 진입할 경우 테스트 커버리지 기준을 명시적으로 설정하여 핵심 로직 보호와 품질 관리를 강화할 계획

<br>

**산출물 저장**

- 정적 분석과 테스트를 모두 통과한 경우에만 프론트엔드 빌드를 수행
- 생성된 정적 산출물은 S3에 브랜치 및 커밋 단위로 저장하여, 추적과 재사용성을 확보

<br>

**오류**

- CI 실행 중 오류가 발생할 경우 해당 실패 정보는 Discord 채널로 자동 전송되어, 팀 내에서 CI 실패를 실시간으로 공유하여 문제 발생 시 빠른 인지와 대응이 가능

<br>

### 도구
pnpm, jest, Github Actions, AWS S3, Discord Webhook

<br>

### 단계
| 단계 | 단계명 | 사용 도구 | 설명 | 실패 조건 |
| --- | --- | --- | --- | --- |
| 1 | 코드 체크아웃 | actions/checkout | Runner에 소스 코드 체크아웃 | checkout 실패 |
| 2 | Node.js 환경 설정 | actions/setup-node | Node.js 20 환경 구성 | 설치 실패 |
| 3 | pnpm 설정 | pnpm/action-setup | pnpm 버전 고정 | 설치 실패 |
| 4 | 환경 변수 주입 | bash + GITHUB_ENV | 브랜치별(dev/prod) 환경 변수 주입 | 변수 누락 |
| 5 | 의존성 설치 | pnpm install | lockfile 기반 의존성 설치 | install 실패 |
| 6 | 정적 분석 | pnpm lint (ESLint) | error 레벨 규칙 위반 검출 | ESLint error 발생 |
| 7 | 테스트 | pnpm test | 단위 테스트 실행 | 실패 테스트 존재 |
| 8 | 빌드 | pnpm build | 정적 산출물 생성 | build 실패 |
| 9 | S3 업로드 | aws s3 sync | 빌드 산출물 업로드 | 업로드 실패 |
| 10 | 실패 알림 | Discord Webhook | CI 실패 시 알림 전송 | Webhook 호출 실패 |

<br>

### 스크립트
**위치 : .github/workflows/frontend-ci.yml**
```yaml
name: Frontend CI

on:
  pull_request:
    branches: [dev, main]
  push:
    branches: [dev, main]

jobs:
  frontend-ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source code
        uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 20
          cache: pnpm

      - name: Setup pnpm
        uses: pnpm/action-setup@v4
        with:
          version: 9

      - name: Set env for dev
        if: github.ref == 'refs/heads/dev' || github.base_ref == 'dev'
        run: |
          echo "VITE_API_URL=${{ secrets.VITE_API_URL_DEV }}" >> $GITHUB_ENV

      - name: Set env for prod
        if: github.ref == 'refs/heads/main' || github.base_ref == 'main'
        run: |
          echo "VITE_API_URL=${{ secrets.VITE_API_URL_PROD }}" >> $GITHUB_ENV

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Run ESLint
        run: pnpm lint

      - name: Run tests
        run: pnpm test

      - name: Build frontend
        run: pnpm build

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ap-northeast-2

      - name: Upload build artifacts to S3
        run: |
          aws s3 sync dist/ s3://frontend-artifacts/${{ github.ref_name }}/${{ github.sha }}/

      - name: Notify Discord on failure
        if: failure()
        env:
          DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
        run: |
          curl -H "Content-Type: application/json" \
          -d "{
            \"content\": \"🚨 **Frontend CI 실패**\\n브랜치: `${{ github.ref_name }}`\\n커밋: `${{ github.sha }}`\\n작성자: `${{ github.actor }}`\\n🔗 https://github.com/${{ github.repository }}/actions/runs/${{ github.run_id }}\"
          }" \
          $DISCORD_WEBHOOK_URL
```

<br>
<br>

## 백엔드

**환경 변수**

- 프론트엔드와 동일하게 브랜치 별 실행 환경에 따라 주입

<br>

**테스트**

- 백엔드 CI 파이프라인에서는 테스트(JUnit5)를 빌드 이전 단계에 배치하여, 코드 변경으로 인한 기능 이상을 조기에 감지하도록 설계
- **테스트 커버리지 관리 목표**
    - 테스트 커버리지는 JaCoCo를 통해 측정
    - 이는 MVP 초기 단계에서 테스트 작성 부담을 줄이기 위해 전체 코드 베이스가 아닌 핵심 로직(도메인/서비스 계층)을 중심으로 관리
    - JaCoCo 리포트를 통해 커버리지를 가시적으로 확인하는 데 중점을 두고, CI 파이프라인의 실패 조건으로는 사용하지 않음
    - 향후 서비스가 MVP 단계를 지나 안정화 단계에 진입할 경우, 커버리지 기준을 명시적으로 설정하여 점진적으로 적용 범위를 확장하고, 품질 관리 수준을 강화할 계획

<br>

**산출물 저장**

- 프론트엔드와 동일
- 테스트를 통과한 경우에만 Spring Boot 애플리케이션을 빌드하여 JAR 파일을 생성
- 생성된 빌드 산출물(JAR)은 S3에 브랜치 및 커밋 단위로 저장하여, 빌드 결과의 추적성과 재사용성을 확보

<br>

**오류**

- 프론트엔드와 동일
- CI 실행 시, 실패 정보는 Discord 채널로 자동 전송

<br>

### **도구**
JUnit5, JaCoCo, Gradle, GitHub Actions, AWS S3, Discord Webhook

<br>
<br>

## 단계
| **단계** | **단계명** | **사용 도구** | **설명** | **실패 조건** |
| --- | --- | --- | --- | --- |
| 1 | 코드 체크아웃 | actions/checkout | Runner에 백엔드 소스 코드 체크아웃 | checkout 실패 |
| 2 | JDK 설정 | actions/setup-java | Java 21 실행 환경 구성 | JDK 설치 실패 |
| 3 | 환경 변수 주입 | bash + GITHUB_ENV | 브랜치별(dev/prod) Spring Profile 주입 | 프로파일 미설정 |
| 4 | Gradle 권한 설정 | chmod | gradlew 실행 권한 부여 | 권한 설정 실패 |
| 5 | 테스트 | Gradle test | 단위 테스트 실행을 통한 기능 검증 | 테스트 실패 |
| 6 | 빌드 | Gradle build | Spring Boot JAR 빌드 | 빌드 실패 |
| 7 | 산출물 업로드 | AWS S3 | JAR 파일을 커밋 단위로 S3 저장 | 업로드 실패 |
| 8 | 실패 알림 | Discord Webhook | CI 실패 시 Discord 알림 전송 | Webhook 실패 |

<br>
<br>

## 스크립트
**위치 : .github/workflows/backend-ci.yml**
<br>
```yaml
name: Backend CI

on:
  pull_request:
    branches: [dev, main]
  push:
    branches: [dev, main]

jobs:
  backend-ci:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout source code
        uses: actions/checkout@v4

      - name: Set up JDK
        uses: actions/setup-java@v4
        with:
          distribution: 'temurin'
          java-version: 21
          cache: gradle

      - name: Set env for dev
        if: github.ref == 'refs/heads/dev' || github.base_ref == 'dev'
        run: |
          echo "SPRING_PROFILES_ACTIVE=dev" >> $GITHUB_ENV

      - name: Set env for prod
        if: github.ref == 'refs/heads/main' || github.base_ref == 'main'
        run: |
          echo "SPRING_PROFILES_ACTIVE=prod" >> $GITHUB_ENV

      - name: Grant execute permission for gradlew
        run: chmod +x gradlew

      - name: Run tests
        run: ./gradlew test

      - name: Build JAR
        run: ./gradlew build -x test

      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ap-northeast-2

      - name: Upload JAR to S3
        run: |
          aws s3 cp build/libs/*.jar \
          s3://backend-artifacts/${{ github.ref_name }}/${{ github.sha }}/app.jar

      - name: Notify Discord on failure
        if: failure()
        env:
          DISCORD_WEBHOOK_URL: ${{ secrets.DISCORD_WEBHOOK_URL }}
        run: |
          curl -H "Content-Type: application/json" \
          -d "{
            \"content\": \"🚨 **Backend CI 실패**\\n브랜치: `${{ github.ref_name }}`\\n커밋: `${{ github.sha }}`\\n작성자: `${{ github.actor }}`\\n🔗 https://github.com/${{ github.repository }}/actions/runs/${{ github.run_id }}\"
          }" \
          $DISCORD_WEBHOOK_URL
```

<br>
<br>

## CI 결과 활용 방안

1. **실패 시 알림 (Discord 연동)**
- CI 파이프라인 실행 중 테스트 실패, 정적 분석 오류, 빌드 실패 등이 발생할 경우, 해당 결과를 Discord Webhook을 통해 지정된 채널로 자동 전송
- 팀 단위로 실시간 공유하여 빠른 대응이 가능하도록 운영
- 알림에는 실패한 단계, 브랜치, 커밋 정보가 포함되어있어, 문제 발생 지점을 빠르게 파악할 수 있음

2. **산출물 추적 및 이력 관리**
- CI 성공 시 생성된 빌드 산출물을 브랜치 및 커밋 단위로 저장하여, 특정 시점의 빌드 결과를 명확히 추적 가능하도록 구성
- 이를 통해 배포 시점의 산출물 식별, 문제 발생 시 원인 커밋 추적 등 운영 단계에서의 활용도를 높임