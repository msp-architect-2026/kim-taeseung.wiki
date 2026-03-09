# 🏛️ Architecture (아키텍처 설계 및 트래픽 흐름)

Kube-Fortune 프로젝트는 시스템의 확장성과 유지보수성을 극대화하기 위해 **관심사 분리(Separation of Concerns)** 원칙을 철저히 준수한 MSA(Microservices Architecture) 구조로 설계되었습니다.

---

## 1. 전체 시스템 아키텍처 도면
*<img width="1201" height="761" alt="Kube-Fortune Architecture Topology" src="https://github.com/user-attachments/assets/14dce592-f724-407a-889b-5437007e94bb" />*
> **[도면 설명]** K8s 클러스터 내부 논리적 구조와 외부 Public 망(Gemini API)과의 통신 흐름을 나타낸 전체 구성도입니다.

---

## 2. MSA (Microservices Architecture) 구조 상세

본 애플리케이션은 `kube-fortune` 전용 네임스페이스 내에 배포되며, 프론트엔드와 백엔드가 철저히 분리되어 동작합니다.

* **🎨 Frontend Layer (React.js):** 사용자에게 직관적인 UI를 제공하며, Nginx 기반으로 정적 리소스를 서빙하는 웹 컨테이너입니다.
* **⚙️ Backend Layer (Python Flask):** 비즈니스 로직을 처리하는 API 중계 서버입니다. 외부 AI API와 K8s Metrics API를 호출하며, DB CRUD 작업을 수행합니다. DBUtils 커넥션 풀을 적용하여 고부하 환경에서의 DB 커넥션 경합을 해소했습니다.
* **🗄️ Database Layer (MySQL):** 사용자의 세션(닉네임)과 사주 데이터를 영구적으로 저장합니다. K8s PV/PVC를 통해 컨테이너 생명주기와 독립적인 데이터 영속성을 보장합니다.

---

## 3. 네트워크 및 트래픽 흐름 (Traffic Flow)

* **📥 Inbound Traffic:** 사용자의 웹 요청(HTTP/80)은 MetalLB가 할당한 VIP(`192.168.64.100`)로 진입합니다. 이후 Ingress Controller가 경로(`/` 또는 `/api`)에 따라 Frontend 또는 Backend 서비스로 라우팅합니다. 노드 장애 시에도 VIP는 유지되어 정상 노드로 자동 라우팅됩니다.
* **🔄 Internal Communication:** Backend 파드는 Service IP(`mysql-service:3306`)를 통해 DB와 통신하며, K8s API Server와도 내부 통신을 수행합니다. DB 비밀번호 등 민감 정보는 K8s `Secret`을 통해 안전하게 주입받습니다.
* **📤 Outbound Traffic:** Backend 파드는 외부망의 Google Gemini API와 안전한 암호화 통신(HTTPS/443)을 수행합니다.

---

## 4. 아키텍처 설계 시 주요 고려사항

* **보안성 (Security):** 모든 외부 요청은 Ingress를 통해서만 들어오며, Backend 파드는 ClusterIP로 보호되는 2-Tier 보안 구조를 채택했습니다.
* **고가용성 (High Availability):** MetalLB LoadBalancer로 노드 장애와 무관한 단일 진입점(VIP)을 확보했습니다. K8s Self-Healing 메커니즘으로 파드 장애 시 자동 재생성되며, Ansible Playbook으로 노드 복구 프로세스를 자동화하여 운영 부담을 최소화했습니다.
* **플랫폼 호환성 (ARM64):** 모든 이미지를 `linux/arm64` 아키텍처로 통일하여 ARM64 환경 호환성 문제를 원천 차단했습니다.

---

## 5. API 명세 및 데이터베이스 스키마 (API & Database Schema)

본 애플리케이션은 외부 AI 통신과 내부 RDBMS 상태 관리를 유기적으로 결합하여 데이터를 처리합니다.

### 5-1. API Specification (RESTful)

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| **GET** | `/api/health` | 파드 헬스체크 (Liveness/Readiness) |
| **GET** | `/api/status` | 파드 메트릭 및 무드등 상태 조회 |
| **POST** | `/api/login` | 닉네임 기반 DB 사용자 등록/로그인 |
| **POST** | `/api/fortune` | AI 운세 생성 요청 (Gemini 연동) |
| **POST** | `/api/fortunes/save` | 운세 결과를 MySQL 보관함에 저장 |
| **GET** | `/api/fortunes/<nickname>` | 특정 사용자의 보관함 리스트 조회 |
| **DELETE** | `/api/fortunes/<nickname>/<id>` | 보관함 내 특정 운세 내역 삭제 |

### 5-2. Database Schema (MySQL)

백엔드 구동 시 동적으로 초기화되는 두 개의 핵심 테이블입니다.

1. **`users` Table:** `id` (PK), `nickname` (Unique), `created_at`
2. **`fortunes` Table:** `id` (PK), `nickname` (Index), `person_name`, `role`, `birthday`, `fortune_text` (LongText), `pod`, `saved_at`

---

## 6. Architectural Decisions & Trade-offs (아키텍처적 의사결정)

**로컬 스토리지(PoC)에서 Stateful K8s 아키텍처로의 진화**

초기 기획 단계에서는 K8s 핵심 인프라(L7 라우팅, 오토스케일링) 검증에 자원을 집중하기 위해 데이터베이스 없이 브라우저의 `localStorage`를 활용하는 무상태(Stateless) 아키텍처를 운용했습니다.

하지만 진정한 클라우드 네이티브 엔지니어링 역량을 입증하기 위해, '데이터 영속성 보장'이라는 새로운 목표를 세우고 아키텍처를 전면 업그레이드했습니다. 클러스터 내부에 MySQL을 배포하고 K8s의 `Persistent Volume (PV)` 메커니즘을 연동함으로써, 파드(Pod)가 강제로 종료되거나 재생성되더라도 사용자의 소중한 데이터가 결코 유실되지 않는 견고한 **Stateful 아키텍처**를 완성했습니다.

**NodePort에서 MetalLB LoadBalancer로의 전환**

초기 구성에서는 `ingress-nginx-controller`를 NodePort 타입으로 운영하여 특정 노드 IP:포트로 직접 접근하는 구조였습니다. HA 검증 #4(워커 노드 셧다운) 테스트에서 해당 노드가 다운되자 파드 재배치는 정상적으로 이루어졌음에도 불구하고 클라이언트가 다운된 노드 IP로 계속 요청을 보내 서비스 접근이 불가한 구조적 한계가 드러났습니다.

이를 해결하기 위해 MetalLB를 도입하여 VIP(`192.168.64.100`)를 Ingress Controller에 할당했습니다. 이후 노드 장애 시에도 동일한 진입점으로 서비스가 유지되며, 클라우드 환경의 LoadBalancer Service와 구조적으로 동일하여 EKS/GKE 마이그레이션 시에도 별도 구조 변경 없이 활용할 수 있습니다.
