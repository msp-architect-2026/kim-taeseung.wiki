# 🏛️ Architecture (아키텍처 설계 및 트래픽 흐름)

Kube-Fortune 프로젝트는 시스템의 확장성과 장애 격리를 극대화하기 위해 **관심사 분리(Separation of Concerns)** 원칙을 철저히 준수한 MSA(Microservices Architecture) 구조로 설계되었습니다. 

본 문서에서는 사용자의 요청이 클러스터로 진입하여 어떻게 처리되고 저장되는지, 전체 시스템의 논리적 구조와 데이터 흐름을 상세히 파헤칩니다.

---

## 1. 전체 시스템 아키텍처 도면

*<img width="1232" height="961" alt="final kube drawio" src="https://github.com/user-attachments/assets/6309dbed-cc5f-4c75-8daa-ae80b0736fa0" />*
> **[도면 설명]** K8s 클러스터 내부의 논리적 리소스 구조와, 외부 Public 망(Gemini API)과의 Inbound/Outbound 통신 흐름을 나타낸 전체 구성도입니다.

---

## 2. MSA (Microservices Architecture) 구조 상세

본 애플리케이션은 `kube-fortune` 전용 네임스페이스 내에 완전히 격리되어 배포되며, 각 계층(Layer)은 서로의 내부 로직을 알 필요 없이 API로만 통신합니다. (한 계층에 장애가 발생해도 시스템 전체가 다운되지 않습니다.)

* **🎨 Frontend Layer (React.js):** 
  * 사용자의 화면(UI)을 담당하는 Nginx 기반의 경량 웹 컨테이너입니다. 점진적 정보 공개(Progressive Disclosure) 패턴을 통해 사용자 경험을 제어합니다.
* **⚙️ Backend Layer (Python Flask):** 
  * 시스템의 두뇌 역할을 하는 API 중계 서버입니다. 외부 AI API 호출, K8s 파드 CPU 메트릭 수집, 그리고 DB CRUD 작업을 총괄합니다. 특히 DBUtils 커넥션 풀을 적용하여 트래픽 스파이크 시 발생하는 병목 현상을 원천 차단했습니다.
* **🗄️ Database Layer (MySQL):**
  * 사용자의 세션과 사주 데이터를 영구적으로 보관하는 철벽 금고입니다. K8s PV/PVC를 마운트하여 컨테이너가 파괴되거나 재생성되어도 데이터 영속성(Stateful)을 완벽하게 보장합니다.

---

## 3. 네트워크 및 트래픽 흐름 (Traffic Flow)

사용자의 요청은 다음과 같은 3단계의 흐름을 거쳐 안전하게 처리됩니다.

* **1️⃣ 진입 (Inbound Traffic):** 
  * 사용자의 웹 요청(HTTP/80)은 MetalLB가 클러스터 외부에 노출한 단일 가상 IP(`192.168.64.100`)로 진입합니다. 
  * 이후 Ingress-Nginx Controller가 URL 경로(`/` 또는 `/api/*`)를 분석하여 Frontend 또는 Backend 서비스로 트래픽을 정확히 라우팅합니다.
* **2️⃣ 내부 처리 (Internal Communication):** 
  * Backend 파드는 하드코딩된 IP가 아닌 K8s 내부 DNS(`mysql-service:3306`)를 통해 DB와 통신합니다. 
  * K8s API Server와 통신해 무드등용 CPU 데이터를 수집하며, DB 비밀번호나 API 키 같은 민감 정보는 K8s `Secret` 리소스를 통해 메모리에 안전하게 주입받습니다.
* **3️⃣ 외부 연동 (Outbound Traffic):**
  * Backend 파드는 사주풀이 생성을 위해 외부망의 Google Gemini API와 안전한 암호화 통신(HTTPS/443)을 수행하고 결과값을 반환받습니다.

---

## 4. 아키텍처 설계 시 주요 고려사항 (Design Principles)

* **보안성 (2-Tier Security):** 모든 외부 요청은 오직 Ingress를 통해서만 들어올 수 있으며, 핵심 비즈니스 로직을 담은 Backend와 DB는 외부망에서 직접 접근할 수 없는 `ClusterIP`로 보호됩니다.
* **고가용성 (High Availability):** 특정 워커 노드가 셧다운(다운)되어도 MetalLB의 VIP는 정상 노드로 즉시 이전되며, K8s Self-Healing 메커니즘이 죽은 파드를 다른 노드에 자동으로 살려내어 무중단 아키텍처를 유지합니다.
* **플랫폼 일관성 (ARM64 Native):** 로컬 가상화 환경(Mac)의 제약을 극복하기 위해 모든 컨테이너 이미지를 `linux/arm64` 플랫폼으로 자체 빌드하여, 아키텍처 호환성 문제(`exec format error`)를 원천 차단했습니다.

---

## 5. API 명세 및 데이터베이스 스키마 (API & DB Schema)

### 5-1. API Specification (RESTful)
프론트엔드와 백엔드가 통신하는 규약입니다. 상태 모니터링부터 AI 연동, DB 제어까지 유기적으로 구성되어 있습니다.

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| **GET** | `/api/health` | 파드 헬스체크 (Liveness/Readiness Probes) |
| **GET** | `/api/status` | 파드 실시간 CPU 메트릭 및 무드등 상태 조회 |
| **POST** | `/api/login` | 닉네임 기반 가상 세션 생성 및 DB 사용자 등록 |
| **POST** | `/api/fortune` | AI 운세 생성 요청 (Gemini 2.5 연동) |
| **POST** | `/api/fortunes/save` | 운세 결과 텍스트를 MySQL 보관함에 영구 저장 |
| **GET** | `/api/fortunes/<nickname>` | 특정 사용자의 전체 운세 보관함 리스트 조회 |
| **DELETE** | `/api/fortunes/<nickname>/<id>` | 보관함 내 특정 운세 내역 단건 삭제 |

### 5-2. Database Schema (MySQL)
백엔드 기동 시 10회 재시도(Retry) 로직을 통해 동적으로 초기화되는 두 개의 핵심 테이블입니다.

1. **`users` Table:** 서비스 접속자 관리 (세션 식별용)
   * `id` (PK), `nickname` (Unique), `created_at`
2. **`fortunes` Table:** 사용자의 사주 결과 및 메타데이터 영구 보관
   * `id` (PK), `nickname` (Index), `person_name`, `role`, `birthday`, `fortune_text` (LongText), `pod` (처리 파드 명), `saved_at`

---

## 🚀 6. 아키텍처의 진화 (Architecture Evolution)

본 프로젝트는 단번에 완성된 것이 아니라, 인프라의 한계를 극복하며 2단계에 걸쳐 구조적으로 진화했습니다. (각 기술의 구체적인 선정 배경은 [[🛠️ Tech Stack & Decisions]](Tech-Stack-and-Decisions)에서 확인하실 수 있습니다.)

**[Phase 1] 가벼운 PoC 구조 (Stateless & NodePort)**
* 초기에는 K8s 인프라 구축에 집중하기 위해 DB 없이 브라우저 `localStorage`에 데이터를 저장하는 **무상태(Stateless)** 구조를 띄었습니다. 
* 또한, 라우팅을 `NodePort` 타입으로 구성하여, 특정 노드의 IP(:포트)로 직접 접근해야 했습니다. 이로 인해 노드 장애 시 파드가 다른 곳으로 정상 대피해도, 사용자는 죽은 노드 IP로 계속 접근하려다 에러를 만나는 한계가 있었습니다.

**[Phase 2] 엔터프라이즈 구조 (Stateful & LoadBalancer)**
* 진정한 인프라 역량을 입증하기 위해, 클러스터 내부에 MySQL을 배포하고 `Persistent Volume(PV)`을 마운트하여 파드 재생성 시에도 데이터가 유실되지 않는 견고한 **상태 유지(Stateful) 아키텍처**로 진화했습니다.
* 구조적 취약점이었던 라우팅은 **MetalLB**를 도입하여 해결했습니다. `NodePort` 대신 가상 IP(VIP)를 할당하는 단일 진입점을 구축함으로써, 노드가 다운되어도 사용자는 동일한 진입점으로 끊김 없이 서비스를 이용할 수 있는 클라우드 수준의 무중단 환경을 완성했습니다.

---
### 🔗 바로가기
[← 🛠️ Tech Stack & Decisions (기술 스택 및 선정 배경)](https://github.com/msp-architect-2026/kim-taeseung/wiki/Tech-Stack-and-Decisions) | [목록](Home) | [🖥️ Infrastructure Setup (클러스터 구성 및 환경 명세) →](https://github.com/msp-architect-2026/kim-taeseung/wiki/Infrastructure-Setup)