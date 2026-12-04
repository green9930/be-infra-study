# 인수인계 학습 커리큘럼

작성: 2026-12-03
대상: 3년차 프론트엔드 개발자 (API response 기획 경험 있음, 백엔드·인프라·OS 학습 경험 없음)

## 학습 카테고리 (기존 담당자 제안)

| # | 카테고리 | 학습 방식 |
|---|---|---|
| 1 | 네트워크 구성과 인프라: 기초 네트워크 구성, 장비들의 역할 | 강의·개념 자료 (기초 다지기 목적) |
| 2 | 클라우드 보안: 권한관리, 네트워크 통제 | 코드베이스 참고 + 실습 |
| 3 | 백엔드 구성: 웹 백엔드 기본 구성, Golang 기초 | 강의·개념 자료 (기초 다지기 목적) |
| 4 | Kubernetes: 전체 기초 구성 + Envoy 등 심화 네트워크 | 강의·개념 자료 (기초 다지기 목적) |
| 5 | 배포: Docker, Kubernetes, Helm | 코드베이스 참고 + 실습 |

1·3·4는 envector-cloud에 필요한 부분만이 아니라 **분야의 기초를 다지는 것**이 목적이다. 그래서 목차는 분야의 표준 흐름을 따르고, 프로젝트 내용은 각 파트 끝 "이 프로젝트에서 보기"로만 연결한다.

## 방식 보완 사항

1. **0번(운영체제 최소 기초)을 선수 과정으로 추가한다.** 네트워크와 컨테이너 모두 OS 위에 서 있다.
2. **2번(클라우드 보안)은 `docs/architecture.md` 정독을 중심으로 한다.** 통제 대부분이 NCP 공공존 쪽(Sub Account IAM, ACG, SSL VPN, NKS `auth_type`)에 있어 개인 실습 환경에서는 재현되지 않고, 비용이 들며, 되돌릴 수 없는 단계도 있다(`deployment.md` §1.2). 실습은 NetworkPolicy 정도로 좁힌다.
   - ⚠️ `infra/k8s-test/kind.yaml`은 kind 기본 CNI(kindnet)를 쓰는데, kindnet은 **NetworkPolicy를 집행하지 않는다.** 정책 실습에는 kind에 Cilium을 따로 올려야 한다.
3. **5번에 IaC(OpenTofu/Terraform)를 포함한다.** `infra/terraform/ncloud`가 VPC·NKS·DB·ACG를 코드로 관리한다.
4. **Envoy는 개념만 4번에서 다루고, 직접 해 보는 건 5번에서 한다.** 직접 배포하고 `HTTPRoute`를 바꿔 보는 게 이해가 빠르다(`deployment.md` §7).
5. **Go는 캡스톤으로 실제 코드 추적을 붙인다.** 직접 기획한 엔드포인트 하나를 서버에서 끝까지 따라간다.
6. **NCP에서 실제로 배포해 보는 건 기존 담당자와 함께 1~2회 한다.** 문서에 없는 "왜"를 물어볼 수 있는 기간은 한정되어 있다.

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

## 1. 네트워크 기초와 인프라

### Part A. 원리 (아래 계층부터)

1. 네트워크 모델: OSI 7계층과 TCP/IP 4계층, 캡슐화
2. L2: MAC 주소, 스위치, ARP
3. L3: IPv4/IPv6, 서브넷과 CIDR, 사설 대역, 라우팅, ICMP
4. NAT와 DHCP
5. L4: TCP(핸드셰이크, 흐름·혼잡 제어, 연결 종료)와 UDP, 포트와 소켓
6. DNS: 계층 구조, 레코드 종류, 재귀·반복 질의, 캐시와 TTL
7. HTTP: 메서드의 의미(멱등성), 상태 코드, 헤더, 쿠키, 캐싱, CORS (화면에서 보던 것을 서버 쪽에서 다시 보기)
8. HTTP/1.1 → 2 → 3, WebSocket, gRPC
9. TLS: 대칭키·비대칭키, 인증서와 CA 체인, 핸드셰이크, mTLS

### Part B. 장비와 아키텍처

10. 장비의 역할: 스위치, 라우터, 방화벽, 로드밸런서(L4 vs L7, 분산 알고리즘), 프록시(정방향·리버스)
11. CDN, VPN, Bastion
12. 클라우드 네트워크: VPC, Public/Private 서브넷, 라우팅 테이블, 인터넷 게이트웨이, NAT 게이트웨이, 보안그룹 (공개 자료가 대부분 AWS 기준이고, NCP와 개념이 1:1로 대응한다)
13. 디버깅 도구: `curl`, `dig`, `ping`, `traceroute`, `nc`, `ss`, `openssl`, `tcpdump`

**이 프로젝트에서 보기:** `docs/architecture.md`의 물리 구성도와 IP 대역 표를 읽고, 요청 하나의 경로(인터넷 → ALB → Envoy → console-api → PostgreSQL)를 따라가 보기

## 3. 백엔드 구성과 Go 기초

### Part A. 웹 백엔드 일반

1. 서버 아키텍처: 모놀리스와 MSA, 계층형 구조(handler·service·repository)
2. API 설계: REST 원칙, 멱등성, 페이지네이션, 버전 관리, 에러 형식
3. 인증과 인가: 세션과 토큰(JWT), OAuth2/OIDC, RBAC
4. 웹 보안: OWASP Top 10, CSRF·XSS·SQL 인젝션, rate limit
5. 데이터베이스 I: 관계형 모델, 정규화, SQL
6. 데이터베이스 II: 인덱스, 트랜잭션과 격리 수준, 락, N+1, 마이그레이션
7. 캐시(Redis)와 캐시 전략
8. 비동기 처리: 메시지 큐, 백그라운드 작업, 스케줄러
9. 확장성: stateless 설계, 수평 확장, 커넥션 풀
10. 관측: 로그·메트릭·트레이스
11. 설정과 시크릿, 12-factor
12. 테스트: 단위·통합·E2E, 테스트 더블

### Part B. Go

13. 언어 철학과 툴체인: `go mod`, `go build/test/vet`, 프로젝트 레이아웃
14. 기본 타입, slice와 map의 내부 구조, 포인터
15. struct, method, interface (구조적 타이핑, TS와 비교), 임베딩
16. 에러 처리: 값으로서의 error, wrapping, `errors.Is/As`, panic과 recover
17. 제네릭
18. 동시성: goroutine, channel, select, `sync`, `context`
19. 표준 라이브러리: `net/http`, `encoding/json`, `database/sql`
20. 테스트: 테이블 기반 테스트, 벤치마크, race detector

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

13. 쿠버네티스 네트워크 모델과 CNI (Calico·Cilium 비교, eBPF)
14. Service: ClusterIP, NodePort, LoadBalancer, kube-proxy, CoreDNS
15. NetworkPolicy
16. 외부 트래픽: Ingress → Gateway API
17. Envoy: listener, route, cluster, endpoint, filter, xDS로 설정을 내려받는 구조
18. Envoy의 두 가지 쓰임: API Gateway(Envoy Gateway)와 서비스 메시의 사이드카(Istio)

**이 프로젝트에서 보기:** 테넌트 하나가 생성될 때 일어나는 일(scheduler → helm → namespace → pods → route)을 따라가기. 참고: `infra/helm/envector-platform/templates`, `docs/architecture.md` §노드풀·§테넌트는 노드를 공유하지 않는다·§NetworkPolicy 실측
