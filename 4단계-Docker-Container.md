# 1. 인프라의 확장

## 인프라 아키텍처 수정

### 트래픽 지표 산정 (MAU / DAU / RPS / QPS)

(1) MAU 가정 (Best / Normal / Worst)

- 기존 MVP 개발 이후 서비스가 어느 정도 안정화된 상황을 가정
- 서비스 목적 (종이 명함의 불편함 해소 및 추가 편의성 제공)에 따라 MAU를 3가지 시나리오로 분리
- 3개월 프로젝트 특성 상, MAU 증가량은 **실제 운영에서 최소 3개월 이상 경과했다고 가정**
- 유사 서비스인 리멤버(Remember)의 MAU는 **2025년 1월 기준 81만 명** 수준임을 감안하여 가정

| 구분 | 가정(요약) | MAU |
| --- | --- | --- |
| Best Case | 연락 접근성(전화/이메일 복사 등) + 명함 없이 사용 가능 + 리뷰 기능이 큰 호응 | 300,000 |
| Normal Case | 타 서비스와 큰 차이는 못 느끼지만 리뷰 기능은 신선 | 100,000 |
| Worst Case | 타 서비스 대비 불편/매력 부족, 지인 간 연결 중심으로 제한적 사용 | 50,000 |

(2) DAU 가정

- 디지털 명함 (유틸성) 서비스 특성상 SNS처럼 매일 높은 사용이 지속되기보다, 업무 시간 내 연결 수요가 높은 비율을 고려하여 **DAU = MAU의 10%**로 가정

| 구분 | MAU | DAU (= MAU × 10%) |
| --- | --- | --- |
| Best Case | 300,000 | 30,000 |
| Normal Case | 100,000 | 10,000 |
| Worst Case | 50,000 | 5,000 |

(3) RPS 산정 (피크타임)

인프라 아키텍처 설계를 위해 피크타임 RPS를 산정하며, **최악의 부하를 가정하기 위해 Best Case 기준으로 피크 RPS를 산정**한다.

**유저 플로우 가정**

- 명함 목록 조회 → 명함 상세 조회 → 사용자 정보 상세 조회 순으로 진행

**요청 수 가정**

- 명함 목록 조회 요청 1개
- 명함 상세 조회 요청 1개
- 사용자 정보 상세 조회 요청 7개
→ 사용자 1명 사용 시 READ 요청 총 9개

**WRITE 포함 가정**

- 워크타임 내 “명함 교환(연결 생성)” 발생을 가정하여 WRITE 요청 1개 포함
→ 사용자 1명 사용 시 총 10개 요청(READ 9 + WRITE 1)

**R/W 비율**

- READ : WRITE = **9 : 1**

**피크타임 사용자 구성**

- 피크타임에 가장 영향을 미치는 직장인 비율을 **0.7**로 가정

**피크 사용 가정**

- 최악 상황에서, 직장인이 **10분 내에 모두 서비스를 이용**한다고 가정

**RPS 계산식**

- `DAU(30000) × Request(10) × Worker_Ratio(0.7) / (Minutes(10) × Seconds(60))`
- 결과: **약 300 RPS**

(4) QPS 산정 (DB 부하)

**쿼리 수 가정**

- READ 요청(9개): 요청 1회당 DB 쿼리 1개 사용 (평균 1Q/req)
- WRITE 요청(1개): 보수적으로 3개 쿼리 사용 (예: 중복 확인 1 + insert 1 + 갱신/로그 1) → 평균 3Q/req

**RPS 분해**

- READ_RPS = Total_RPS × (9/10) = **약 270 RPS**
- WRITE_RPS = Total_RPS × (1/10) = **약 30 RPS**

**DB_QPS 산정**

- DB_QPS = (READ_RPS × 1) + (WRITE_RPS × 3)
- 결과: **약 360 QPS**

### 1.1.2 요청-응답 시 메모리 사용량 (Working Set)

(1) 서비스 특성

- 텍스트 중심 데이터 + READ 비중이 높음
- WRITE(리뷰/연결/프로필 변경 등)는 일반적으로 READ보다 처리 시간이 길어질 수 있음
    - 검증/변환/중복체크/트랜잭션/로깅 등 추가
    - 예: 회원가입 시 기존 명함과 연결, 명함 추가 시 OCR 등

> 요청당 메모리(워킹셋) 뿐 아니라 **요청이 시스템에 머무는 시간(지연)**까지 함께 반영하여 피크 워킹셋을 산정한다.
> 

(2) 목표 응답 지연(피크 기준)

- READ 목표 지연: **300ms (0.3s)**
- WRITE 목표 지연: **600ms (0.6s)**
    - WRITE가 READ 대비 느리다고 가정한 이유:
        - DB write(잠금/인덱스 갱신/로그 flush), 트랜잭션, 중복 체크 등이 붙기 쉬워
        - 피크 상황에서 READ 대비 2배 지연으로 가정

(3) 요청 1건 처리 시 추가 워킹셋(요청당 메모리) 가정

- READ 요청당 워킹셋: **2MiB**
    - 기존 빅뱅배포 문서 추정치 유지
- WRITE 요청당 워킹셋: **10MiB**
    - 입력 JSON 파싱 + validation + DTO 변환
    - 중복 체크/권한 확인을 위한 추가 조회
    - 특정 로직에서 비동기 배치 혹은 AI 작업(OCR 등) 발생 가능

(4) 피크 동시 처리량(동시 in-flight 요청 수) 추정

- 설계 기준 RPS = 300RPS, R/W = 90:10
    - READ RPS = 270RPS
    - WRITE RPS = 30RPS
- 동시 요청수(READ) = 270RPS × 0.3s = **81**
- 동시 요청수(WRITE) = 30RPS × 0.6s = **18**
- 총 동시 요청수 = 81 + 18 = **약 100**

(5) 피크 워킹셋 메모리 요구량(서비스 계층 합)

- READ 워킹셋 = 81 × 2MiB = **약 160MiB**
- WRITE 워킹셋 = 18 × 10MiB = **약 180MiB**
- 합계 워킹셋(요청 처리 기준) = **약 340MiB**

> 운영 여유(오버헤드/GC/버퍼/추가 로직)를 반영하여 피크 워킹셋을 약 700MiB로 산정한다.
> 

## 인스턴스 구성(개수/구조) 결정

### 현재 상황

- 단일 인스턴스(t3.medium)에 모든 서버가 동시에 동작
- DB는 RDS 사용

### 발생할 수 있는 문제점

1. 단일 인스턴스 기반으로 **SPOF** 발생 가능
(인스턴스 장애/재부팅/네트워크 이슈/배포 작업 등으로 전체 서비스 다운)
2. t3.medium(버스터블) 특성상 지속 부하에서 CPU 크레딧 소진/추가 요금(무제한 모드) 등으로 비용·성능 예측이 어려움
3. 동일 인스턴스 내 Node/JVM/Python 동시 동작으로 CPU/메모리/디스크 I/O 경합 발생 가능
4. 격리 미흡 시 특정 서버(AI 작업 등)가 리소스를 장시간 점유하면 다른 서버까지 병목/실패로 전파 가능
5. nohup 기반 운영은 자동 복구/의존성 순서 제어/표준 헬스체크 연동이 약해 운영 리스크 증가
6. 로그/메트릭이 로컬 파일에 집중될 경우 디스크 증가로 장애 유발 및 장애 분석 지표 분산 문제 발생 가능

### 문제 해결을 위한 선정 기준

1. 단일 장애점(SPOF)이 남지 않도록 구성
2. 피크 기준 확장 가능한 구조 우선
3. 비용 기준으로 인스턴스 타입 및 구조 선택
4. 자동 복구 + 표준 헬스체크 + 무중단 배포 가능 구성
5. Failover 대응 가능 구조

### 아키텍처 구조 대안 비교 (A vs B)

| 구분 | A. 서버 별 인스턴스 분리 | B. 인스턴스 하나에 서버를 두고 scale-out |
| --- | --- | --- |
| 안정성 | 서버별 리소스 확보로 안정성 증가 | 서비스 단위 리소스가 분산되어 병목 원인 파악/완화가 상대적으로 어려움 |
| 장애 영향 | 특정 서버 인스턴스 장애 시 영향 범위 제한 | 인스턴스 장애 시 해당 인스턴스 내 서비스가 동시 영향 |
| 확장 효율 | 병목 서버만 선별적으로 scale-out 가능 | 병목이 아닌 서비스까지 함께 scale-out 될 수 있음 |
| 비용 효율 | 필요한 서버만 증설 가능 | 동일 효과를 위해 더 많은 인스턴스 증설이 필요할 수 있음 |

> 2번/3번 항목의 정량 수치는 벤치마킹 자료를 찾지 못해 운영 상황에서 직접 측정 예정
> 

**결론:** **A. 서버 별 인스턴스 분리** 선택

## 서비스별 인스턴스 개수 산정

### 트래픽 분배 가정

- Spring Boot: 기본 API 트래픽 대부분 처리
- FastAPI: AI 기능 호출 트래픽만 처리
- AI 호출 비율을 보수적으로 5%로 가정 시
    - Spring RPS = 약 285 RPS
    - FastAPI RPS = 약 15 RPS

### 서비스별 인스턴스 개수(최소/권장)

| 서비스 | 최소 | 권장 | 산정 근거(요약) |
| --- | --- | --- | --- |
| Spring Boot | 2 | 4 | SPOF 제거 + 무중단 배포 기본 조건 / 피크 설계 기준에서 안정성 확보 |
| FastAPI | 2 | 2 | SPOF 제거 + 무중단 배포 기본 조건 / AI 비율 5% 가정 기준 운영 후 지표 기반 증설 |
| Next.js | 2 | 2 | SPOF 제거 + 무중단 배포 기본 조건 / 정적 자산은 CDN으로 흡수 가정 |
| Redis | 2 (Primary 1 + Replica 1) | 2 | 캐시/세션 의존 기능의 SPOF 방지 / 장애 시 승격·교체로 Failover 대응 |

## 서버 별 인스턴스 스펙 산정

### 베이스라인 측정 (컨테이너 단위)

- 컨테이너 구성 확인
    
    ```bash
    root@ip-10-0-1-9:/home/ubuntu# docker ps -a
    CONTAINER ID   IMAGE                            COMMAND                  CREATED          STATUS                      PORTS                                                    NAMES
    8e033270805f   usernamehan/testnext:latest      "docker-entrypoint.s…"   33 seconds ago   Up 16 seconds               0.0.0.0:3000->3000/tcp, [::]:3000->3000/tcp              fe
    97ed22dfdb1e   usernamehan/hkt-fastapi:latest   "uvicorn app.main:ap…"   33 seconds ago   Exited (1) 12 seconds ago                                                            fastapi
    a41c7a419d66   usernamehan/hkt-backend:latest   "java -jar app.jar"      33 seconds ago   Exited (1) 1 second ago                                                              be
    b082393ac4b4   redis:7-alpine                   "docker-entrypoint.s…"   34 seconds ago   Up 32 seconds (healthy)     0.0.0.0:6379->6379/tcp, [::]:6379->6379/tcp              redis7
    150131357a33   mysql:8.0                        "docker-entrypoint.s…"   34 seconds ago   Up 32 seconds (healthy)     0.0.0.0:3306->3306/tcp, [::]:3306->3306/tcp, 33060/tcp   mysql8
    ```
    
- 컨테이너 리소스 측정
    - docker 설치 후 컨테이너 실행 후 `top` / `docker stats`로 측정
    - 도커 런타임 메모리 사용량 합계: 약 **205MiB(204.9MiB)**
    
    ```bash
    root@ip-10-0-1-9:/home/ubuntu# docker stats --no-stream
    CONTAINER ID   NAME      CPU %     MEM USAGE / LIMIT     MEM %     NET I/O           BLOCK I/O         PIDS
    6b7e5a748b82   fe        33.62%    308.8MiB / 3.747GiB   8.05%     9.28kB / 4.72kB   102MB / 123kB     39
    e42a450162ed   be        57.70%    100.8MiB / 3.747GiB   2.63%     964B / 126B       17.1MB / 77.8kB   21
    041064e53beb   redis7    3.88%     3.145MiB / 3.747GiB   0.08%     1.79kB / 126B     4.58MB / 0B       6
    8d43f6d163a0   mysql8    6.84%     354.4MiB / 3.747GiB   9.24%     1.94kB / 126B     31.1MB / 17MB     39
    08b538b694ce   fastapi   37.18%    26.52MiB / 3.747GiB   0.69%     308B / 84B        8.93MB / 0B       1
    ```
    
- 워크로드(컨테이너) 메모리
    
    
    | 구성 요소 | 측정치(약) |
    | --- | --- |
    | Next.js | 310MiB |
    | Spring Boot | 100MiB |
    | Redis | 3MiB |
    | MySQL | 355MiB *(※ 운영 DB는 RDS 사용 가정)* |
    | FastAPI | 30MiB |

### Next.js 인스턴스 스펙

- 정적 파일 서빙 방식 선택
    - 정적 자산은 **S3 + CloudFront**로 제공 (국내 서비스, 비용 우선)
    
    <img width="100%" alt="next" src="https://github.com/user-attachments/assets/f3afc101-3fe3-437f-87d1-69599c4a0510" />
    
    - `.static` 용량: 약 **900KB**
    - 월 전송량 가정: `DAU 30000 × 0.9MB ≒ 27GB`
- 대안 비교
    - **A. Next.js에서 정적파일 서빙**
        - ALB 통해 진입 → 시간당 + LCU 기반 과금
        - 비용 항목(예시): `$0.0225/ALB-hour + $0.008/LCU-hour`
        - LCU 측정 항목을 대역폭으로 가정하여 비용식을 구성
    - **B. S3 단독 정적파일 서빙**
        - S3 Standard GET: 1,000건당 `$0.0004`
        - Internet Data Transfer OUT: `$0.09/GB`
        - 캐싱이 없어 매 요청마다 비용 발생
    - **C. S3 + CloudFront 서빙**
        - CloudFront 플랫 요금제 기준
            - Free: 100GB + 1M 요청 / Pro: $15에 50TB + 10M 요청
        - CloudFront ↔ AWS 오리진 간 데이터 전송 자동 면제
        - 현재 가정 기준 Free 요금제 사용 가능
- 선택
    - 최종적으로 비용이 가장 적게 드는 **C안(S3 + CloudFront)** 선택
- 인스턴스 타입
    - Next.js 서버 부담 트래픽이 상대적으로 적다고 가정
    - 메모리 산정
        - OS: 약 500MiB
        - 컨테이너 워크로드: 약 310MiB
    - **t4g.small** 사용

### Spring Boot 인스턴스 스펙

- 근거 요약
    - 상단에서 피크 워킹셋(서비스 계층 합)을 **약 700MiB**로 산정
    - Spring 인스턴스 4대 기준으로 워킹셋을 분산한다고 가정
- 메모리 산정
    - OS: 약 500MiB
    - 컨테이너 워크로드: 약 100MiB
    - (4대 기준) 서버 워킹셋 분배: 약 175MiB/인스턴스
- 인스턴스 타입
    - **t4g.small**

### FastAPI 인스턴스 스펙

- 근거 요약
    - AI 기능 호출 트래픽만 처리 (피크 중 50RPS 가정)
    - 워커 당 메모리 가정: 약 20MiB (ASGI/WSGI 비교 벤치마킹 자료 기반)
- 메모리 산정
    - OS: 약 500MiB
    - 컨테이너 워크로드: 약 30MiB
    - 워커 메모리: 20MiB × 2
        - (50 RPS 기준) 비동기 처리 시 vCPU 2개로 처리 가능하다고 가정
- 인스턴스 타입
    - **t4g.small**

## Redis 인스턴스 스펙 (Self-managed)

- 데이터 관리 오버헤드
    
    ```
    - Redis 3.2.2 기준
    Key: 50 bytes
    Strings: 30 bytes
    Lists: 15 bytes
    Sets: 75 bytes
    ZSets: 120 bytes
    Hashes: 100 bytes
    ```
    
- Key/Value 크기 가정
    - Key 형식: `(도메인):(기능):(API):(id)`
        - 도메인 6B + 기능 6B + API 6B + id 10B + 구분자 ':' 3B = **31B (~32B)**
    - Value 형식: String(JSON) 평균 **1,024 bytes**
- 캐시 누적량 가정
    - 캐싱 데이터는 DB 배치 Input 후 삭제한다고 가정
    - 누적량: WRITE RPS × 10분(600초)
        - `100 × 600 = 60,000`
- 메모리 요구량
    - 1개 항목 메모리: Key 82 bytes + Value 1054 bytes ≒ **1200 bytes**
    - 총합: `60,000 × 1200 bytes ≒ 65MiB`
- 인스턴스 타입
    - 메모리 산정(예시)
        - OS: 약 500MiB
        - 기본 Redis: 약 11MiB
        - 캐시 메모리: 약 65MiB
    - **t4g.small**
- 구성
    - 최소 2대(Primary 1 + Replica 1)

### ElastiCache를 사용하지 않은 이유 (비용 비교)

- 비교 전제
    - 3개월(2160시간) 간 100만 KRW 운영비 기준으로 운영 비용 산정
    - 변동비(대역폭/요청 처리량 등)는 생략하고 시간당 과금만 비교
- 비용 비교 (시간당 기준 누적)
    
    
    | 항목 | A안: t4g EC2 8대 + ElastiCache + ALB + RDS + S3 + CF | B안: t4g EC2 10대 + ALB + RDS + S3 + CF |
    | --- | --- | --- |
    | EC2 | 8 × 0.0208 × 2160 = **$359.42** | 10 × 0.0208 × 2160 = **$449.28** |
    | ElastiCache | 2노드 × 0.032 × 2160 = **$138.24** | **$0** |
    | ALB(고정) | 0.0225 × 2160 = **$48.60** | 0.0225 × 2160 = **$48.60** |
    | 합계(비교 대상) | **$497.66** | **$449.28** |
- 결론
    - RDS/S3/CloudFront는 A/B안 동일 조건으로 가정
    - B안이 약 **$48.38** 저렴하므로 ElastiCache 대신 직접 운영으로 결정

## 인프라 아키텍처 다이어그램

- 4단계 인프라 구성도
    
    <img width="100%" alt="4단계_인프라" src="https://github.com/user-attachments/assets/0e013a55-f93a-4b2e-9a91-bb358a9b0db7" />
    

---

# 2. 컨테이너화 도입

## 가상화 도입의 필요성

| **현재 배포**  | **요구 사항** | **상세 내용** |
| --- | --- | --- |
| 단일 인스턴스 내 다수 서비스 배포 | **서비스 단위 격리** | - 의존성/포트/런타임 충돌 가능성 발생
- 글로벌 패키지 업데이트로 인한 영향 전파
- 단일 서비스의 장애가 전체 시스템으로 전파될 수 있음 |
| 수동 구성 기반 | **패키징 및 자동화된 프로비저닝**  | - 장애 대응 시 환경 재현성 부족
- 신규 인스턴스 구축 시 동일 환경 재현 어려움
- 초기 구축/확장 시 운영 비용 큼
- 구성 드리프트 발생 가능 |
| 개발/운영 환경 불일치 | **환경 일관성 확보 (local/dev/prod)** | - 환경 차이로 인한 예상 불일치 발생
- 테스트/배포 품질에 영향 |

** 프로비저닝: 필요한 컴퓨팅 자원을 준비하고 배치하며, 사용이 끝난 자원을 회수하는 작업

** 구성 드리프트: 시스템 구성이 의도하지 않은 상태로 점진적으로 이탈하는 현상

> **격리된 실행 환경, 패키징 및 자동화된 프로비저닝을 통한 환경 재현성과 환경 일관성 확보를 필요** →  **가상화 도입 결정**
> 

## 가상화 도구

<img width="100%" alt="가상화도구" src="https://github.com/user-attachments/assets/27477ba9-4f71-4d58-890c-878e207e9c08" />

| **구분** | **VM** | **Container** |
| --- | --- | --- |
| 가상화 방식 | 하이퍼바이저 기반 가상화 | **애플리케이션 가상화** |
| 이미지 내 패키징 구성 요소  | App + Runtime + Lib + Guest OS | App + Runtime + Lib |
| 격리 단위 | 게스트 OS 단위 격리 | 프로세스 단위 격리 |
| OS 의존성 | 의존성 없음. | 리눅스 기반의 기능과 호스트 OS에 의존성 |
| 운영 모델의 Mutable | O ( 실행 중 서버 상태 변경 가능) | X (이미지 교체 기반 변경) |
| 실행 관리 | 명령형 운영 | **선언적 운영** |
| 환경의 재현성 및 일관성 | 구성 드리프트 발생 가능 | **변경 불가한 이미지 기반 배포로 일관성 확보** |
| 이미지 용량 | 일반적으로 GB 단위 | 일반적으로 MB 단위 |
| 수평 확장 | 부적합 (OS 단위 확장) | 적합 (프로세스 단위 확장) |
| 배포/롤백 난이도 | 높음 (스냅샷/재설치, mutable) | **낮음 (태그 전환, immutable)** |
| CI/CD 통합 | 상태 변경이 가능해 적합하지 않음.  | 태그 기반의 전환이 빨라 적합 |
| 클라우드 사용 목적 | 인프라 레벨 가상화  | **애플리케이션 레벨 가상화** |
| 주요 사례 | DB, GPU, Multi-tenant 보안 | Web, API, Microservice, Worker |

### 컨테이너 선택

- OS 레벨의 격리가 필요하지 않은 애플리케이션 레벨의 배포
- **격리된 실행 환경, 패키징 및 자동화된 프로비저닝을 통한 환경 재현성과 환경 일관성을 제공**
- 불변한 컨테이너 이미지 기반의 배포로 실행 환경의 재현성과 이식성을 제공
- 선언적 구성 방식으로 배포/롤백/확장/복구 등의 운영 절차 자동화 가능
- **애플리케이션 배포와 운영의 부담을 줄이고 CI/CD 기반의 운영 효율을 확보하기 위해 컨테이너를 선택**

## 컨테이너 도구
| **구분** | **Docker** | **Podman** | **Buildah** | **Kaniko** | **containerd** |
| --- | --- | --- | --- | --- | --- |
| Container Build | O | 🔼 <br> (내부적으로 Buildah 활용) | O | O |  |
| Container Runtime | O <br> (내부적으로 containerd 활용) | O |  |  | O |
| 제공 서비스 | Build + Run + Network + Volume + Logs + Compose | Run + Network(CNI) + Volume + Pod + Logs + Systemd + REST API | Build 전용 | Build 전용 | Runtime 전용 |
| 운영 난이도 | 낮음(개발자·운영 통합형) | 중간(systemd·CNI 조합) | 낮음(CI 친화) | 중간(성능 튜닝 필요 | 높음(운영을 도와주는 기능이 없어 오케스트레이터 없이 사용불편) |
| 표준 OCI 생태계 | OCI Image Spec / OCI Runtime Spec / OCI Distribution 표준 호환 가능 | OCI Image Spec / OCI Runtime Spec / OCI Distribution 표준 | OCI Image Spec 표준 | OCI Image Spec / OCI Distribution 표준 | OCI Runtime Spec / OCI Distribution 표준 |
| 빌드/런타임 분리 설치 가능(통합형) | X | O |  |  |  |

> 표준 OCI 생태계
> 
> - 상호 운용성과 이식성 증가, 공급업체 종속성을 방지
> - 즉, Build 도구와 Runtime 도구가 서로 교체 가능한 생태계

### 빌드 도구

| 구분 | Docker | Buildah | Kaniko |
| --- | --- | --- | --- |
| Daemon  | 필요 | 불필요 | 불필요 |
| Rootless | 제한적 지원 | 지원 | 지원 |
| OCI 표준 이미지 | X (호환 가능) | O | O |
| 레이어 처리 | 커널 overlayfs | 커널 overlayfs <br> userspace tar/merge | userspace tar/merge |
| Build cache | O <br> : Dockerfile 단계 캐싱 | O <br>: 제한적 사용 | 로컬 캐시는 없음, remote 레이어 비교 기반 활용 |
| 빌드 성능 | 빠름 | 빠름 | 느림 |
| Idle cost | 64.4 MB | 0 | 0 |

**idle cost: 유휴 상태일 때 발생하는 비용

### Idle Cost

1. Docker 
    - dockerd + containerd 데몬 상시 실행
    - Mem: 29.0MB(dockerd) + 35.4 MB(containerd), CPU: ~327ms
    
    <img width="100%" alt="docker1" src="https://github.com/user-attachments/assets/afdc06d8-0657-4564-b57e-3f0b078a241d" />

    <img width="100%" alt="docker2" src="https://github.com/user-attachments/assets/67b82869-c75d-4497-be38-25568617cccf" />
    
2. Buildah + Kaniko: daemonless로 빌드 시에만 프로세스 발생

### **레이어처리 방식에 따른 캐시/빌드 성능**

| **방식** | **설명** | **성능 영향** |
| --- | --- | --- |
| **커널 overlayfs 기반** | 커널 레벨에서 파일 변경만 COW(copy-on-write) 방식으로 레이어 병합 | 캐시 활용이 효율적이며 빌드 속도 빠름 |
| **userspace tar/merge 기반** | tarball로 레이어 생성 후 사용자 공간에서 병합 | 레이어가 많거나 파일 수가 많은 경우 비용 증가(CPU, I/O) 및 캐시 비효율 |

### Docker와 Buildah 자원 사용량

동일 서비스 이미지를 동일 하드웨어 환경에서 빌드·실행하여 자원 사용량을 비교

(1) 빌드 시간 비교

| **도구** | **모드** | **실행 종료까지의 총 경과 시간** |
| --- | --- | --- |
| **Buildah** | Cold | **3:07.93** |
| **Buildah** | Warm | **2:39.54** |
| **Docker** | Cold | **2:51.07** |
| **Docker** | Warm | **1:34.10** |

Docker는 **overlayfs 기반 레이어 캐싱 최적화** 로 Warm mode 실행 시 성능이 빨라 반복 빌드에 유리

(2) Peak RSS 비교

| **도구** | **모드** | **Max RSS** |
| --- | --- | --- |
| **Buildah** | Cold | **6,796 KB** |
| **Buildah** | Warm | **6,796 KB** |
| **Docker** | Cold | **6,884 KB** |
| **Docker** | Warm | **6,820 KB** |

** RSS: OS에서 잡고 있는 물리 메모리

(3) 데몬 기반 idle 메모리 비교

| **도구** | **모드** | **실행 전 MEM** | **실행 후 MEM** | **증가** |
| --- | --- | --- | --- | --- |
| **Docker** | Cold | 32,248 KB | 39,464 KB | **+7,216 KB** |
| **Docker** | Warm | 38,648 KB | 39,464 KB | **+816 KB** |
| **Buildah** | Cold | 20,082 KB | 27,800 KB | **+7,718 KB** |
| **Buildah** | Warm | 27,803 KB | 34,644 KB | **+6,841 KB** |

### **runtime 도구**

| **구분** | **Docker** | **Podman** | **containerd** |
| --- | --- | --- | --- |
| Daemon | O | X | O |
| OCI Runtime Spec | O | O | O |
| rootless | X | O | O(제한) |
| 재시작 정책 | docker 기반 제공 | systemd 기반 제공 | 없음 |
| health check | docker 기반 제공 | systemd 기반 제공 | 없음 |
| 모니터링 | docker 기반 제공 | journalctl/cgroups | 없음 |
| CLI UX | docker | podman | ctr |
| UX | 개발자 중심 통합 CLI 제공 | OS 수준 **서비스 운영 경험** | API 통합에 적합 |
| idle cost | 64.4 MB | 거의 없음 | 35.4 MB |
| 운영 난이도 | 좋음 | 좋음 | 높음 <br> ( 재시작 정책, 모니터링 등의 기능 제공 없음) |

### Docker와 podman 실행 시 자원 사용량

- 동일한 컨테이너 이미지로 동일 하드웨어 환경에서 빌드·실행하여 자원 사용량을 비교

| **항목** | **Docker** | **Podman** |
| --- | --- | --- |
| daemon | O | X  |
| idle RAM | ~148MB | 0 |
| container 당 RAM | ~10MB | ~12MB |
| idle CPU | dockerd + containerd 고정 소모 | 거의 없음 |
| 운영 프로세스 | dockerd/containerd | conmon |

### 컨테이너화 도구 선정

- **한정된 비용과 확장성을 고려한 인프라 전략과의 적합성**
    - 단일 고사양 인스턴스를 사용하는 대신, **최적화된 인스턴스를 여러 대 구성하는 방식**을 채택

- **Runtime 도구 선정 (Podman)**
    - Daemonless한 구조로 CPU/MEM 자원 효율성이 더 높은 Podman 선정
    - 오케스트레이션을 사용하지 않기 때문에, containerd 대비 systemd 기반 제공 기능으로 운영 난이도도 좋은 Podman 선택

- **Build 도구 선정 (Buildah)**
    - Podman이 OCI 기반의 실행 환경을 사용하므로, 빌드 단계에서도 OCI Image Spec을 지원하는 Buildah를 선택
    - OCI 선택으로 확장성 고려
    - Docker가 warm start 시 캐시 효율이 더 좋으나,. CI/CD 환경은 대부분 cold build로 실행하여 장점이 제한적

## 서비스 내 컨테이너화 도입 범위

| **기준** | **설명** |
| --- | --- |
| 1. 패키징이 필요한가? | 외부 의존성 버전 일치 / 실행 환경 재현성 필요 여부 |
| 2. 격리된 환경 구축이 필요한가? | 동일 인스턴스 내 다중 애플리케이션의 충돌 가능성 |
| 3. 스케일 아웃이 빈번한가? | 트래픽 증가 시 스케일 아웃 필요 여부 |
| 4. 배포 주기가 빠른가? | 기능/버그/핫픽스에 따른 업데이트 주기 |
| 5. 롤백/복구가 자주 발생하는가? | 장애 발생 시 이전 버전으로 빠르게 복귀 필요 여부 |

<br>

| 기준 | Next.js | Spring Boot | FastAPI | Redis | MySQL |
| --- | --- | --- | --- | --- | --- |
| 1. 패키징이 필요한가? | Node + 패키지 버전에 따른 환경 재현 필요  | JVM + Gradle 의존성 + JDK/JRE 버전에 따른 환경 재현 필요 | Python 런타임 + 패키지 버전 영향 | 실행 환경 재현 요구 낮음 | 실행 환경 재현 요구 낮음 |
| 2. 격리된 환경 구축이 필요한가? | pnpm / global node / 시스템 node 간 충돌 가능성 | 클래스패스 충돌 / 버전 충돌 가능성 | venv는 OS 라이브러리 충돌 해결 불가 | 인스턴스 단위 격리가 안정성에 유리 | 인스턴스 단위 격리가 안정성에 유리 |
| 3. 스케일 아웃이 빈번한가? | SSR 시 CPU/메모리 부담으로 스케일 아웃 필요 | RestAPI 뿐만 아니라, 채팅/AI 요청 증가에 따라 스케일 아웃 필요 | AI 요청 지연 + CPU 부하에 따른 스케일 아웃 필요 | 특수 확장 필요(Cluster이나 샤딩) | 특수 확장 필요 (레플리카 셋이나 샤딩) |
| 4. 배포 주기가 빠른가? | 기능 확장 및 UI 변경이 잦음 | 기능 확장이 잦음 | 기능 확장이 잦음 | 느림. | 느림 |
| 5. 롤백/복구가 자주 발생하는가? | 롤백 요구 존재 | 롤백 요구 존재 | 롤백 요구 존재 | 버전 롤백보다 Failover가 더 중요 | 버전 롤백보다 데이터 무결성이 중요 |
| 6. 환경의 일관성(local/dev/prod) | 실행 환경과 무관하게 일관성 필요 | 실행 환경과 무관하게 일관성 필요 | 실행 환경과 무관하게 일관성 필요 | 환경 일관성보다 운영 안정성이 우선 | 환경 일관성보다 데이터 무결성이 우선 |
| 컨테이너화 적용 결정 | O | O | O | X  | X  |

<br>

## 컨테이너화 기대 효과

| **도입 전 문제** | **도입 후 해결 방식** | **문제 해결에 대한 기술적 근거** | **결과 효과** |
| --- | --- | --- | --- |
| **의존성 충돌** | 컨테이너 단위의 실행 환경 패키징 / runtime 격리 | 패키지 버전, system libs, 런타임 패키징 | 환경 일관성 확보, 격리된 환경 구축 으로 충돌 제거 |
| **환경 재현 불가 (local/dev/prod 불일치)** | 이미지 기반 실행 환경의 아티팩트화 | 실행 환경까지 컨테이너 이미지로 배포 | 환경 재현성 |
| **구성 드리프트** | immutable 컨테이너 모델 적용 | 컨테이너 이미지는 변경 불가  | 환경 안정성 향상, 환경 재현성 향상 |
| **스케일 아웃 시 어려움** | 이미지 기반 스케일 아웃 | 이미지 기반 스케일 아웃 가능 | 부하 대응 능력 향상 |
| **수동 운영 비용** | health check, restart 정책, 로그 제어, systemd 통합(Podman) | 운영 자동화 | 운영 효율 향상 |
| **build/run 역할 분리 불가** | Buildah(build), Podman(run) 분리 | 필요에 따른 역할 분리 | 파이프라인 효율화 / 실행 환경 독립 / 비용 최적화 |
| **배포 속도 느림** | 이미지 pull로 배포 모델 전환 | 이미지 태그 전환으로 빠름 | 배포 속도 단축 / 롤백 간소화 |
| **시스템 자원 비효율** | 컨테이너 스케줄링/분리 | 컨테이너는 모니터링 도구를 활용하여 메모리 사용량 가시성·제약·추적 가능 | 비용 최적화 / 리소스 효율 개선 |

## 컨테이너 이미지

### 프론트엔드(Next.js)

**베이스 이미지 선정**

> Next.js: 15.5 버전 사용 → node 18 이상 필요 <br>
개발 환경: node.js version 24
> 

- 컨테이너 기반 배포에서는 동일 이미지 기반 용량
    - full > slim > alpine 순
- alpine 도입을 고려했지만 대부분의 Linux 서버는 glibc 기반인 반면, alpine은 musl libc 기반
    - 외부 바이너리 또는 언어 런타임이 재빌드 필요한 경우 발생으로 빌드 시간 증가

**운영 환경과의 호환성과 빌드 효율을 고려하여 slim을 선택**

**레이어 캐시 효율**

- 의존성과 애플리케이션 코드를 분리하여 의존성 레이어 재사용 → **레이어 캐시 효율을 극대화**

```docker
# 의존성 설치
FROM node:24-slim AS deps
WORKDIR /workspace
RUN corepack enable

COPY package.json pnpm-lock.yaml ./
RUN pnpm install --frozen-lockfile

FROM node:20-slim AS builder
WORKDIR /workspace
RUN corepack enable

# 의존성 재사용
COPY --from=deps /workspace/node_modules ./node_modules

COPY . .
RUN pnpm build

FROM node:24-slim AS runner
WORKDIR /workspace
RUN corepack enable

COPY --from=builder /workspace/.next ./.next
COPY --from=builder /workspace/public ./public
COPY --from=builder /workspace/node_modules ./node_modules

EXPOSE 3000
CMD ["pnpm", "start"]
```

### 백엔드(Spring Boot)

- 기준
    1. 빌드 캐시/레이어 캐시 최대화
    2. 런타임 이미지 용량 최적화
    3. 컨테이너 메모리에 맞춘 JVM 튜닝
- JDK 버전은 백엔드 개발자의 설계에 맞춰 추후 수정 가능

```yaml
# backend/Containerfile

# Build Time Stage, 2번 기준에 맞게 빌드타임/런타임 분리
FROM eclipse-temurin:21-jdk-jammy AS builder
WORKDIR /workspace

# 1번 기준에 맞게 의존성 먼저 복사
COPY gradlew gradlew.bat settings.gradle* build.gradle* gradle.properties* ./
COPY gradle ./gradle

RUN chmod +x ./gradlew
# Gradle 캐시 저장
RUN ./gradlew --no-daemon dependencies

# 소스 복사
COPY . .

# 빌드, 테스트와 분리할 상황이므로 테스트 제외 빌드
ARG SKIP_TESTS=true
RUN ./gradlew --no-daemon bootJar -x test

# Runtime Stage, 2번 기준에 맞게 빌드타임/런타임 분리
FROM eclipse-temurin:21-jre-jammy AS runtime
WORKDIR /app

# non-root
RUN useradd -r -u 10001 app && chown -R app:app /app
USER app

COPY --from=builder /workspace/build/libs/*.jar /app/app.jar

# 컨테이너 메모리 제한에 따른 JVM 힙 비율 설정
ENV JAVA_TOOL_OPTIONS="-XX:MaxRAMPercentage=75.0 -Dfile.encoding=UTF-8"
EXPOSE 8080
ENTRYPOINT ["java","-jar","/app/app.jar"]

```

### AI(FastAPI)

- 기준
    1. pip install 빌드 시간 단축을 위한 캐싱
    2. 런타임 이미지 단순화
    3. 환경 재현성 및 운영 단순화

```yaml
# fastapi/Containerfile

# Build Time Stage, Debian slim 계열로, 기본 이미지보다 가벼움
FROM python:3.12-slim AS deps
WORKDIR /app

# 1번 기준, requirements.txt 변화 없으면 pip install 스킵
COPY requirements.txt ./

# 이미지에 pip install 캐시 안 남기기 위해 빌드타임에서 진행
RUN python -m venv /opt/venv \
  && /opt/venv/bin/pip install --upgrade pip \
  && /opt/venv/bin/pip install --no-cache-dir -r requirements.txt

# 2) Runtime Stage, 이 이미지의 경우 C 확장/시스템 라이브러리 의존성 존재 시 python:3.12 사용 예정
FROM python:3.12-slim AS runtime
WORKDIR /app

# non-root
RUN useradd -r -u 10001 app
USER app

# Build Time 중 만든 venv 복사
COPY --from=deps /opt/venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"

# 앱 소스 복사
COPY --chown=app:app . .

EXPOSE 8000
# 프로젝트 엔트리포인트에 맞게 조정(app.main:app 등)
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]

```

## 컨테이너 이미지 저장소

---

### 현재 상황

- 기존에는 서비스 저장소(Frontend/Backend/AI)에서 빌드 산출물(zip)을 생성해 S3에 업로드하고,
    
    Cloud 저장소가 Release Manifest(ReleaseID 조합 고정 파일)를 기준으로 CodeDeploy Blue/Green 배포를 트리거했다.
    
- 컨테이너 기반으로 전환하면서 배포 스크립트에서 **[ 레지스트리 인증 → 이미지 pull → 컨테이너 실행 ]** 흐름이 안정적으로 동작해야 한다.

### 선정 기준

1. CodeDeploy 스크립트 기반 배포 방식에서 인증 및 pull을 안정적으로 자동화할 수 있는가?
2. 별도 구축 없이 바로 사용할 수 있는 관리형 서비스인가?
3. 비용이 과도하지 않고 운영에서 예측 가능한가?
4. 위 3개를 충족한다면 보안(접근통제/감사)과 속도(배포 안정성)를 추가로 고려한다.

### 후보군 비교

| 후보 | 1) 인증·pull 자동화(CodeDeploy/EC2) | 2) 관리형 여부 | 3) 비용 예측성 | 4) 보안/배포 안정성 | 판단 |
| --- | --- | --- | --- | --- | --- |
| **A. ECR Private** | **EC2 IAM Role(인스턴스 프로파일)로 로그인 자동화**가 가장 깔끔함. 장기 토큰(PAT) 저장 불필요 | **완전 관리형** | 저장/트래픽이 AWS 과금체계로 **예측 가능** | 리포지토리 정책/IAM으로 접근통제 명확 + 외부 레이트리밋 변수 적음 | **선택** |
| **B. GHCR** | EC2에서 pull하려면 보통 **PAT/토큰 관리**가 필요(저장/회전/유출 리스크) | 관리형 | 정책/요금이 변할 수 있어 장기 예측성은 ECR보다 약함 | GitHub 장애/정책 변경에 배포 안정성 영향 가능 | 차선 |
| **C. Docker Hub** | 인증 없이도 되지만, 운영에선 결국 계정/토큰 관리가 생김 | 관리형 | 플랜/레이트리밋/정책 영향 큼 | **레이트리밋/정책이 배포 안정성을 직접 흔듦**(pull 실패=배포 실패) | 제외 |
| **D. Self-hosted** | 인증/권한은 통제 가능하지만 **운영 부담이 폭증**(HA/백업/패치/디스크) | 직접 운영 | 인스턴스/스토리지/운영비가 고정+변동으로 복잡 | 레지스트리 자체가 SPOF/운영대상 | 제외 |
| **E. S3 tar + docker load** | 레지스트리 인증은 단순할 수 있으나 **레지스트리 기능 자체가 없음**(레이어/디제스트/동시 pull 최적화/표준 API) | S3는 관리형이지만 레지스트리는 아님 | 전송량/배포시간/디스크 사용량이 커져 예측 어려움 | 롤백/추적/재현성이 약해짐(“이미지 식별/검증”이 취약) | 제외 |

### 결론: AWS ECR (Private) 선택

- ECR은 AWS 관리형 레지스트리로 별도 구축이 필요 없고,
    
    EC2 배포 환경에서는 **인스턴스 프로파일(IAM Role)** 을 통해 레지스트리 인증을 자동화할 수 있어
    
    배포 서버에 장기 토큰(PAT 등)을 저장하지 않고도 안정적으로 pull이 가능하다.
    
- 또한 리포지토리 단위 권한 제어(IAM/리포지토리 정책)로 접근 통제가 명확해 운영 리스크를 줄일 수 있다.
- 비용 측면에서도 ECR은 완전 무료는 아니지만 저장비가 예측 가능한 수준($0.10/GB·월)이며,
    
    운영 서비스에서 가장 중요한 **“배포 시 pull 실패/인증 실패로 인한 장애”** 가능성을 낮추는 것이 우선이라 ECR을 최종 선택했다.
    

## 이미지 구분 방식 (Release 단위 고정)

### 현재 상황

- FE/BE/AI가 각각 따로 빌드되고, 최종 배포는 배포 책임자가 동일 개발 선상 조합을 골라 Manifest로 고정해서 스테이징 → 운영으로 올린다.
- 즉, 배포 단위는 서비스 1개 이미지가 아니라 **릴리즈(조합) 1개**이다.

### 이미지를 구분할 수 있어야 하는 이유

- 어떤 코드/의존성으로 빌드된 건지 추적이 필요하다.
- ReleaseID 기준으로 조합 고정이 필요하다.
- 장애 시 원인 추적/롤백을 빠르게 하려면, 현재 운영 이미지 식별자가 명확해야 한다.

### 이미지 구분(식별) 방식

- 각 서비스(Frontend/Backend/AI)는 CI에서 빌드 시점에 **커밋 SHA(또는 빌드번호) 기반 태그**로 이미지를 식별한다.
- 배포 시에는 태그만 사용하는 대신 **이미지 digest 기반으로 고정**하여,
    
    동일 ReleaseID에서 항상 동일 이미지를 재현 가능하게 한다.
    

### Release Manifest(조합 고정) 운영 방식

- 배포 책임자는 서비스별 이미지 식별자(tag/digest)를 조합하여 **Release Manifest(ReleaseID)** 로 고정한다.
- 스테이징 검증(헬스체크/스모크) 통과 시 **동일 Manifest를 운영에 그대로 적용**하여 무중단 배포 및 롤백을 단순화한다.

| 구분 | 식별자 | 목적 |
| --- | --- | --- |
| 서비스 빌드(개별) | tag (commit SHA / build number) | 추적성(어떤 코드로 빌드됐는지) |
| 배포 고정(재현) | digest | 동일 Release에서 동일 이미지 보장 |
| 릴리즈 단위(조합) | Release Manifest(ReleaseID) | FE/BE/AI 조합 고정, 스테이징→운영 동일 적용 |

---

## 인스턴스 당 컨테이너 개수

### 현재 상황

- 오케스트레이터 없이 CodeDeploy 기반으로 CI/CD를 진행 중이다.
- 모든 인스턴스는 **t4g.small(vCPU 2, Memory 2GiB)** 을 사용한다.

### 고려해야 할 점

### 인스턴스 리소스(vCPU 2, Memory 2GiB)에서 컨테이너를 분리하는 운영 포인트

- 얻는 점
    - 프로세스 격리로 장애 영향 범위가 **“컨테이너 단위”** 로 줄어든다.
    - 컨테이너별 자원 상한(CPU/메모리)을 설정하여 특정 서비스의 리소스 폭주를 방지할 수 있다.
- 잃는 점
    - 포트/헬스체크/로그/배포 스크립트/ALB 타겟 관리 등 운영 복잡도가 증가한다(추가 스크립트 및 관리 포인트 필요).
    - 오케스트레이터가 없는 환경에서는 **호스트 장애 시 N개 컨테이너가 동시에 종료**되어 운영 안정성이 상대적으로 불리해질 수 있다.

---

### 결론: 서비스별 컨테이너 개수 결정

| 서비스 | 인스턴스 당 컨테이너 수 | 결정 요약 |
| --- | --- | --- |
| Next.js | 1 | 가용 메모리가 약 800MiB 수준으로, 동일 호스트에서 다중 컨테이너로 분리 시 메모리 여유가 빠르게 감소하여 안정성이 저하될 수 있다. |
| Spring Boot | 1 | 가용 메모리가 약 1GiB 수준이며, JVM 특성상 메모리/GC 영향이 커서 동일 호스트 내 다중 JVM은 중복 오버헤드를 유발한다. 컨테이너는 1개로 두고 스레드풀/커넥션풀을 vCPU 2에 맞춰 조정하는 방식이 운영적으로 단순하다. |
| FastAPI | 1 | 가용 메모리가 약 1GiB 수준이며, RunPod/GPT API 호출은 I/O 대기가 길어지는 패턴이다. 컨테이너 수 증가보다 `uvicorn --workers` 및 동시성 제한으로 제어하는 편이 단순하다(예: vCPU 2 → workers 2). |

---

### 운영 적용 포인트 (오케스트레이터 없이 운영 시)

- 컨테이너 개수를 늘리는 대신, **컨테이너 내부 동시성 파라미터**로 처리량/안정성을 제어한다.
    - Spring Boot: 스레드풀 / 커넥션풀 / 타임아웃 튜닝
    - FastAPI: `uvicorn --workers` / 동시 요청 제한(세마포어, 큐잉, 타임아웃) / 외부 API 호출 타임아웃
- 컨테이너 단위 자원 제한(`-memory`, `-cpus`)은 “폭주 방지” 목적에 우선 적용하고,
    
    배포 스크립트/헬스체크/로그 수집이 단순한 구성을 유지한다.
    

## 컨테이너 네트워크 관리

### 현재 상황

- 인스턴스 분리 후 **각 인스턴스 당 컨테이너 1개**씩 운영한다.
- ALB가 최전방에서 요청을 받아 프록시 패스 및 로드밸런싱을 수행한다.

### 네트워크 흐름

- ALB → Next.js 인스턴스 2대 (컨테이너 1개)
- ALB → Spring 인스턴스 4대 (컨테이너 1개)
- Spring → FastAPI 인스턴스 2대 (컨테이너 1개)
- Spring → RDS / Redis

---

### Host Network vs. Bridge Network

| 구분 | Host Network | Bridge Network |
| --- | --- | --- |
| 네트워크 모델 | 컨테이너가 호스트의 네트워크 namespace를 공유 | 컨테이너가 브릿지 네트워크에 연결 |
| NAT/포트매핑 | NAT 없음 (직접 바인딩) | NAT 및 포트매핑 필요 |
| 포트 관리 | 호스트 포트와 직접 충돌 가능 | 외부 노출 포트 제어로 충돌 회피 가능 |
| 배포/교체 방식 | 동일 호스트 내 “동일 포트 2개 컨테이너” 운영이 어려움 | 포트 매핑으로 동일 컨테이너 포트를 유지하며 병렬 기동 가능 |
| 장점(핵심) | 경로 단순, 오버헤드 최소, 성능/디버깅 단순 | 서비스 디스커버리/내부 DNS/포트 유연성 |
| 단점(핵심) | 포트 충돌 시 설계 제약 발생 | NAT/포트매핑/룰 관리로 구성 복잡도 증가 |

### Host Network

- 컨테이너가 호스트의 네트워크 namespace를 그대로 공유한다.
- NAT 과정을 거치지 않는다.
- 호스트 네트워크를 공유하므로 배포 시 “한 호스트에서 컨테이너만 교체하며 포트를 분리하는 방식”이 제약된다.

### Bridge Network

- 컨테이너를 컨테이너 도구의 브릿지 네트워크에 붙이고 외부 노출을 제어할 수 있다.
- NAT 매핑 과정이 필요하다.
- 외부에 노출된 포트를 제어하면 컨테이너 내부 포트는 동일하게 유지할 수 있다.

---

### 결론: Host Network 선택

- 현재 설계는 **인스턴스 단위로 스케일/배포**를 진행할 예정이며,
    
    동일 호스트에서 2개 컨테이너를 동시에 띄워 포트를 분리하는 구조(병렬 기동/포트 스왑)를 전제로 하지 않는다.
    
- ALB가 L7 프록시/헬스체크/로드밸런싱을 담당하므로,
    
    컨테이너 간 서비스 디스커버리/내부 DNS 등 Bridge의 장점이 **현 구조에서는 활용도가 낮다.**
    
- 따라서 네트워크 경로를 단순화(추가 NAT/포트매핑 구성 최소화)하고
    
    운영 스크립트를 단순화하기 위해 **Host Network를 선택한다.**