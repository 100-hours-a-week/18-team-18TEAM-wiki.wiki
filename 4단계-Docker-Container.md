- [ ]  인스턴스 몇 개 써야할지
    - 현재 상황
        - 현재 단일 인스턴스(t3.medium)에 모든 서버가 동시에 돌아가고 있으며 DB는 RDS를 사용
        - 발생할 수 있는 문제점
            1. 단일 인스턴스이므로 서버 자체가 SPOF인 상황이라 인스턴스 장애/재부팅/네트워크 이슈/배포 작업 중 장애 등에 의해 전체 서비스가 다운될 가능성 존재
            2. t3.medium은 버스터블 인스턴스라 “일시적 스파이크”에는 유리하지만, 95RPS 같은 부하가 지속되면 CPU 크레딧 소진/추가 요금(무제한 모드) 등으로 비용·성능이 예측 불가능해질 수 있음
            3. 단일 인스턴스(2 vCPU, 4GiB 메모리) 내에서 Node, JVM, Python이 동시에 동작하면 CPU/메모리/디스크 I/O가 서로 경합하여 예측 불가능한 상황이 발생할 수 있음
            4. 격리되지 않은 상태라 하나의 서버가 리소스를 오래 점유하게 된다면(AI 작업 등) 다른 서버에 속도 저하나 병목 현상으로 인한 요청 실패 등 문제가 퍼질 수 있음
            5. nohup 기반 운영은 프로세스가 비정상 종료되었을 때 자동 복구, 의존성 순서 제어, 표준화된 헬스체크 연동이 약해 운영 리스크가 큼
            6. 로그/메트릭이 로컬 파일(be.log 등)에만 쌓이면 디스크 사용량 증가로 장애를 유발하거나, 장애 분석 시점에 필요한 지표/로그가 분산되어 원인 파악이 늦어질 수 있음
        - 문제를 해결하기 위한 기준
            1. 단일 장애점(SPOF)이 남지 않도록 구성
            2. 피크 기준으로 확장 가능한 구조를 우선
            3. 비용 기준으로 인스턴스 타입 및 구조 선택
            4. 자동 복구 + 표준 헬스체크 + 무중단 배포가 가능한 구성
            5. Failover 대응이 가능한 구조
        - 인프라 아키텍처
            - A. 서버 별 인스턴스 분리 vs B. 인스턴스 하나에 서버들 두고 scale-out
                1. B안은 서비스 전체적인 관점에서 단일 장애점은 해소되지만 각 서버(Frontend, Backend, FastAPI)가 사용할 수 있는 리소스량이 적어지고, 인스턴스가 터지게 되면 서비스 전체가 받을 수 있는 요청 수가 1/인스턴스 수 만큼 감소하게 됨
                A안의 경우 각 서버(Frontend, Backend, FastAPI)가 사용할 수 있는 리소스량이 증가하기 때문에 서버 안정성이 증가하고 인스턴스가 터지게 되더라도 서비스 전체가 받을 수 있는 요청 수 감소가 비교적 적음
                2. 피크 기준 확장(스케일아웃)을 고려할 때 B안의 경우 병목이 걸린 서버 뿐만이 아닌 다른 여유로운 서버까지 모두 증가가 되고 1에서 언급했듯이 병목이 걸린 서버가 사용할 수 있는 리소스량이 A안에서 스케일아웃 하는 것에 비해 효과가 적다.
                3. 서버 당 Frontend/Backend/FastAPI에 리소스를 1/3씩 할당한다고 가정하면, 2번과 같은 상황에서 같은 효과를 보기 위해 B안의 경우는 인스턴스 3대를 늘려야 하고 A안의 경우는 병목이 걸린 서버 인스턴스 한 대만 늘리면 되기 때문에 A안이 비용적 측면에서 더 유리하다.
                
                ⇒ 2번/3번 수치에 대한 자료는 벤치마킹 자료를 찾지 못 해 운영 상황에서 직접 측정 예정
                
                **결론:** A. 서버 별 인스턴스 분리 선택
                
            - 각 서버 별 인스턴스 선택
                - 베이스라인 측정
                    
                    ```bash
                    root@ip-10-0-0-28:/home/ubuntu# docker ps
                    CONTAINER ID   IMAGE       COMMAND                  CREATED         STATUS         PORTS                                                    NAMES
                    d637ddebe524   mysql:8.0   "docker-entrypoint.s…"   4 seconds ago   Up 3 seconds   0.0.0.0:3306->3306/tcp, [::]:3306->3306/tcp, 33060/tcp   mysql8
                    ```
                    
                    - docker container 하나 띄운 상황
                    
                    <img width="1710" height="1039" alt="도커 컨테이너 하나 띄웠을 때" src="https://github.com/user-attachments/assets/3322454d-4eb7-4a85-8867-f363698e5d22" />
                    
                    - 도커 컨테이너의 리소스 사용량을 측정하기 위해 t3.micro로 docker 설치 후 컨테이너 하나(mysql) 실행 후 top 측정
                    - 도커 런타임 메모리 사용량 합계: 약 205MiB(204.9MiB)
                    
                    ```bash
                    root@ip-10-0-0-28:/home/ubuntu# docker stats --no-stream
                    CONTAINER ID   NAME      CPU %     MEM USAGE / LIMIT     MEM %     NET I/O       BLOCK I/O         PIDS
                    c0f5dfcf6b7b   mysql8    0.43%     364.7MiB / 957.3MiB   38.09%    806B / 126B   78.7MB / 13.1MB   38
                    root@ip-10-0-0-28:/home/ubuntu#
                    ```
                    
                    - 도커 컨테이너(mysql) 워크로드: 약 365MiB(364.7MiB)
                    
                    ```bash
                    root@ip-10-0-0-28:/home/ubuntu# docker stats --no-stream
                    CONTAINER ID   NAME      CPU %     MEM USAGE / LIMIT     MEM %     NET I/O       BLOCK I/O   PIDS
                    54036098d468   test      100.14%   121.3MiB / 957.3MiB   12.67%    806B / 126B   0B / 0B     14
                    ```
                    
                    - 도커 컨테이너(SpringBoot) 워크로드: 약 120MiB(121.3MiB)
                    
                - FE:
            - 아키텍처도 추가 예정