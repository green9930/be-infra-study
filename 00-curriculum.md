# 인수인계 학습 커리큘럼

작성: 2026-12-03
대상: 3년차 프론트엔드 개발자 (API response 기획 경험 있음, 백엔드·인프라·OS 학습 경험 없음)

## 학습 카테고리 (기존 담당자 제안)

| #   | 카테고리                                                  | 학습 방식                         |
| --- | --------------------------------------------------------- | --------------------------------- |
| 1   | 네트워크 구성과 인프라: 기초 네트워크 구성, 장비들의 역할 | 강의·개념 자료 (기초 다지기 목적) |
| 2   | 클라우드 보안: 권한관리, 네트워크 통제                    | 코드베이스 참고 + 실습            |
| 3   | 백엔드 구성: 웹 백엔드 기본 구성, Golang 기초             | 강의·개념 자료 (기초 다지기 목적) |
| 4   | Kubernetes: 전체 기초 구성 + Envoy 등 심화 네트워크       | 강의·개념 자료 (기초 다지기 목적) |
| 5   | 배포: Docker, Kubernetes, Helm                            | 코드베이스 참고 + 실습            |

1·3·4는 envector-cloud에 필요한 부분만이 아니라 **분야의 기초를 다지는 것**이 목적이다. 그래서 목차는 분야의 표준 흐름을 따르고, 프로젝트 내용은 각 파트 끝 "이 프로젝트에서 보기"로만 연결한다.

## 방식 보완 사항

1. **0번(운영체제 최소 기초)을 선수 과정으로 추가한다.** 네트워크와 컨테이너 모두 OS 위에 서 있다.
2. **2번(클라우드 보안)은 `docs/architecture.md` 정독을 중심으로 한다.** 통제 대부분이 NCP 공공존 쪽(Sub Account IAM, ACG, SSL VPN, NKS `auth_type`)에 있어 개인 실습 환경에서는 재현되지 않고, 비용이 들며, 되돌릴 수 없는 단계도 있다(`deployment.md` §1.2). 실습은 NetworkPolicy 정도로 좁힌다.
   - ⚠️ `infra/k8s-test/kind.yaml`은 kind 기본 CNI(kindnet)를 쓰는데, kindnet은 **NetworkPolicy를 집행하지 않는다.** 정책 실습에는 kind에 Cilium을 따로 올려야 한다.
3. **5번에 IaC(OpenTofu/Terraform)를 포함한다.** `infra/terraform/ncloud`가 VPC·NKS·DB·ACG를 코드로 관리한다.
4. **Envoy는 개념만 4번에서 다루고, 직접 해 보는 건 5번에서 한다.** 직접 배포하고 `HTTPRoute`를 바꿔 보는 게 이해가 빠르다(`deployment.md` §7).
5. **Go는 캡스톤으로 실제 코드 추적을 붙인다.** 직접 기획한 엔드포인트 하나를 서버에서 끝까지 따라간다.

## 권장 순서

**0 → 1 → 4 기초 → 5 → 3 → 2**

---

## 0. (선수) 운영체제 최소 기초

1. 운영체제가 하는 일: 커널과 사용자 공간, 시스템 콜
2. 프로세스와 스레드, 스케줄링, 시그널
3. 메모리: 가상 메모리, 스택과 힙
4. 파일 시스템, 파일 디스크립터, "모든 것은 파일"
5. 사용자·권한·퍼미션
6. 리눅스와 셸 실무: 패키지, 환경변수, 파이프, 자주 쓰는 명령
7. 컨테이너의 정체: namespace, cgroup (4·5번으로 넘어가는 다리)
8. 네트워크 계층과 운영체제: OSI 7계층과 TCP/IP 4계층, 캡슐화, IP(L3)·TCP/UDP(L4)·HTTP(L7), 소켓, L4와 L7 장비 (1번으로 넘어가는 다리)

## 1. 네트워크 기초와 인프라

### Part A. 원리 (아래 계층부터)

1. 네트워크 모델: OSI 7계층과 TCP/IP 4계층, 캡슐화 (뼈대는 0부 8장에서 봤으므로 여기서는 심화)
2. L2: MAC 주소, 스위치, ARP
3. L3: IP 주소란 무엇인가, IPv4/IPv6, 공인(public) IP와 사설(private) IP, 서브넷 대역과 서브넷 마스크(`255.255.255.0` ↔ `/24`), CIDR 계산, 라우팅, ICMP
4. NAT와 DHCP
5. L4: TCP(핸드셰이크, 흐름·혼잡 제어, 연결 종료)와 UDP, 포트와 소켓
6. DNS: 도메인이 IP로 바뀌는 과정, 계층 구조, 레코드 종류, 재귀·반복 질의, 캐시와 TTL
7. HTTP: 메서드의 의미(멱등성), 상태 코드, 헤더, 쿠키, 캐싱, CORS (화면에서 보던 것을 서버 쪽에서 다시 보기)
8. HTTP/1.1 → 2 → 3, WebSocket, gRPC
9. TLS: 대칭키·비대칭키, 인증서와 CA 체인, 핸드셰이크, mTLS

### Part B. 장비와 아키텍처

10. 장비의 역할: 스위치, 라우터, 방화벽, 로드밸런서(L4 vs L7, 분산 알고리즘), 프록시(정방향·리버스)
11. 트래픽 방향: inbound/outbound와 ingress/egress (기준점이 어디냐에 따라 방향이 갈리고, 방화벽·클라우드·K8s가 같은 개념을 다른 이름으로 부른다)
12. 방화벽 설정: 규칙의 구성(방향·출발지·목적지·프로토콜·포트·허용/거부), 규칙 평가 순서, 기본 거부(default deny), stateful vs stateless
13. 네트워크 망 구성 방식: 내부망·외부망과 망분리, DMZ, 계층별 망 분리(웹·앱·DB 3-tier), 관리망과 접근 경로
14. CDN, VPN, Bastion
15. 클라우드 네트워크: VPC, Public/Private 서브넷, 서브넷 대역 설계, 라우팅 테이블, 인터넷 게이트웨이, NAT 게이트웨이, 보안그룹과 네트워크 ACL (공개 자료가 대부분 AWS 기준이고, NCP와 개념이 1:1로 대응한다. NCP의 ACG가 보안그룹이다)
16. 디버깅 도구: `curl`, `dig`, `ping`, `traceroute`, `nc`, `ss`, `openssl`, `tcpdump`

**이 프로젝트에서 보기:** `docs/architecture.md`의 물리 구성도와 IP 대역 표를 읽고, 요청 하나의 경로(인터넷 → ALB → Envoy → console-api → PostgreSQL)를 따라가 보기

## 3. 백엔드 구성과 Go 기초

### Part A. 웹 백엔드 일반

1. 웹 서비스의 구성: 프론트엔드와 백엔드의 역할 분담, 요청 하나가 브라우저에서 DB까지 가는 길, 렌더링 방식(CSR·SSR)과 BFF, 백엔드가 맡는 일의 전체 지도 (프론트엔드에서 보던 것을 반대편에서 보기)
2. 서버 아키텍처: 모놀리스와 MSA(그 사이의 모듈러 모놀리스), 계층형 구조(handler·service·repository)
3. 도메인 중심 설계: 도메인 모델, 엔티티·값 객체·애그리거트, 바운디드 컨텍스트, 의존성 방향(헥사고날·클린 아키텍처), 트랜잭션 경계
4. API 설계: REST 원칙, 멱등성, 페이지네이션, 버전 관리, 에러 형식
5. 인증과 인가: 세션과 토큰(JWT), OAuth2/OIDC, RBAC
6. 웹 보안: OWASP Top 10, CSRF·XSS·SQL 인젝션, rate limit
7. 데이터베이스 I: 관계형 모델, 정규화, SQL
8. 데이터베이스 II: 인덱스, 트랜잭션과 격리 수준, 락, N+1, 마이그레이션
9. 캐시(Redis)와 캐시 전략
10. 비동기 처리: 메시지 큐, 백그라운드 작업, 스케줄러
11. 확장성: stateless 설계, 수평 확장, 커넥션 풀
12. 관측: 로그·메트릭·트레이스
13. 설정과 시크릿, 12-factor
14. 테스트: 단위·통합·E2E, 테스트 더블

**이 프로젝트에서 보기:** console-api 한 프로세스가 뜨고 요청을 받고 내려가기까지(`backend/cmd/console-api/main.go`)를 읽으며, 각 장의 개념이 실제로 어떤 선택으로 나타났는지 보기 (세션 토큰 대신 JWT를 쓰지 않은 이유, Redis 없이 DB로 한 rate limit, 메시지 큐 대신 PostgreSQL `LISTEN/NOTIFY`, `docs/error-contract.md`의 에러 형식)

### Part B. Go

15. 언어 철학과 툴체인: `go mod`, `go build/test/vet`, 프로젝트 레이아웃
16. 기본 타입, slice와 map의 내부 구조, 포인터
17. struct, method, interface (구조적 타이핑, TS와 비교), 임베딩
18. 에러 처리: 값으로서의 error, wrapping, `errors.Is/As`, panic과 recover
19. 제네릭
20. 동시성 I: 동시성이 왜 중요한가(서버는 동시에 오는 요청을 받는다, 스레드 vs goroutine, Go 런타임 스케줄러), goroutine, channel, select (0부 2장의 프로세스·스레드와 이어 보기)
21. 동시성 II: `sync`(Mutex, WaitGroup), `context`로 취소와 타임아웃 전파, 자주 나는 버그(데이터 레이스, 데드락, goroutine 누수)
22. 표준 라이브러리로 서버 만들기: `net/http`, `encoding/json`, `database/sql`, graceful shutdown
23. 테스트: 테이블 기반 테스트, 벤치마크, race detector

### Part C. 캡스톤

직접 기획한 엔드포인트 하나(예: 탈퇴 409, 가입 코드)를 `backend/cmd/console-api` → `internal/middleware` → handler → `internal/store` → `backend/migrations` 순서로 추적하기

## 4. Kubernetes

### Part A. 기초

1. 컨테이너와 오케스트레이션이 필요한 이유
2. 클러스터 구조: control plane(API server, etcd, scheduler, controller manager)과 노드(kubelet, container runtime, kube-proxy)
3. 선언형 모델과 컨트롤러, reconcile 루프
4. kubectl과 매니페스트 구조
5. 워크로드: Pod, ReplicaSet, Deployment, StatefulSet, DaemonSet, Job/CronJob
6. 배포 전략: 롤링 업데이트, 롤백, probe(liveness·readiness·startup)
7. 설정: ConfigMap, Secret
8. 스토리지: Volume, PV/PVC, StorageClass
9. 리소스: requests/limits, QoS 클래스, HPA, Cluster Autoscaler
10. 스케줄링: label과 selector, taint/toleration, affinity/anti-affinity
11. 보안: Namespace, RBAC, ServiceAccount, Pod Security
12. 확장: CRD와 Operator 패턴

### Part B. 네트워크 심화

(인수인계 문서 기준으로 심화 과정이다. 스테이징 실습 뒤로 미뤄도 된다. 단 16·17장은 5번 실습 전에 개념만이라도 본다.)

13. 쿠버네티스 네트워크 모델과 CNI (Calico·Cilium 비교, eBPF)
14. Service: ClusterIP, NodePort, LoadBalancer, kube-proxy, CoreDNS
15. NetworkPolicy: ingress/egress 규칙과 기본 거부 (1번 11·12장의 방화벽 개념을 Pod 단위로 다시 보기)
16. 외부 트래픽: Ingress → Gateway API
17. Envoy: listener, route, cluster, endpoint, filter, xDS로 설정을 내려받는 구조
18. Envoy의 두 가지 쓰임: API Gateway(Envoy Gateway)와 서비스 메시의 사이드카(Istio)

**이 프로젝트에서 보기:** 테넌트 하나가 생성될 때 일어나는 일(scheduler → helm → namespace → pods → route)을 따라가기. 참고: `infra/helm/envector-platform/templates`, `docs/architecture.md` §노드풀·§테넌트는 노드를 공유하지 않는다·§NetworkPolicy 실측

## 5. 배포: 가상화, IaC, 패키지 (코드베이스 + 실습)

인수인계 문서의 트랙 3 순서를 따른다. 이론은 짧게, 나머지는 스테이징 구축 실습에서 직접 한다.

1. 가상화와 컨테이너: VM과 컨테이너의 차이, 왜 쓰는가 (0부 7장의 namespace·cgroup을 도구 쪽에서 다시 보기, 간단히)
2. Docker: Dockerfile, 이미지와 레이어, 레지스트리 (`backend/Dockerfile`)
3. IaC: OpenTofu/Terraform의 상태(state), plan/apply, 모듈 (`infra/terraform/ncloud`)
4. Helm: 차트, values, 릴리스와 롤백 (`infra/helm/envector-platform`, `backend/internal/tenantchart`)
5. Envoy Gateway와 `HTTPRoute` 직접 바꿔 보기 (`deployment.md` §7)

## 일정 (인수인계 문서 기준)

| 기간          | 내용                          | 그 전에 끝낼 것                  |
| ------------- | ----------------------------- | -------------------------------- |
| ~12/20        | 강의·개념 자료                | 0, 1, 4 Part A, 5번 1~2장 이론   |
| 12/21 ~ 12/27 | 스테이징 서버 구축 + 실습 (2·5번) | 기존 담당자와 함께 진행          |
| 12/28 ~ 1/3   | 실습 계속                     |                                  |

마지막 단계는 envector-cloud 코드 분석(3부 Part C 캡스톤 포함)이다.
