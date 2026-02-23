# 🏛️ Architecture (아키텍처 설계 및 트래픽 흐름)

Kube-Fortune 프로젝트는 시스템의 확장성과 유지보수성을 극대화하기 위해 **관심사 분리(Separation of Concerns)** 원칙을 철저히 준수한 MSA(Microservices Architecture) 구조로 설계되었습니다. 

---

## 1. 전체 시스템 아키텍처 도면
*<img width="1201" height="761" alt="Kube-Fortune Architecture Topology" src="https://github.com/user-attachments/assets/14dce592-f724-407a-889b-5437007e94bb" />*
> **[도면 설명]** K8s 클러스터 내부 논리적 구조와 외부 Public 망(Gemini API)과의 통신 흐름을 나타낸 전체 구성도입니다.

---

## 2. MSA (Microservices Architecture) 구조 상세
본 애플리케이션은 `fortune-ns`라는 독립된 네임스페이스 내에 배포되며, 프론트엔드와 백엔드가 철저히 분리되어 동작합니다.

* **🎨 Frontend Layer (React.js):** 사용자에게 직관적인 UI를 제공하며, Nginx 기반으로 정적 리소스를 서빙하는 무상태(Stateless) 컨테이너로 동작합니다.
* **⚙️ Backend Layer (Python Flask):** 핵심 비즈니스 로직을 처리하는 API 중계 서버입니다. 외부 AI API(Gemini)와 통신하며, 클러스터 내부의 K8s Metrics API를 호출하여 파드 리소스 상태를 수집합니다.

## 3. 네트워크 및 트래픽 흐름 (Traffic Flow)
* **📥 Inbound Traffic:** 사용자의 웹 요청(HTTP/80)은 Ingress Controller로 들어와 경로(`/` 또는 `/api`)에 따라 라우팅됩니다.
* **🔄 Internal Communication:** Backend 파드는 ServiceAccount 권한으로 K8s API Server를 호출하며, Secret과 ConfigMap을 통해 안전하게 설정을 주입받습니다.
* **📤 Outbound Traffic:** Backend 파드는 NAT를 거쳐 외부망의 Google Gemini API와 안전한 암호화 통신(HTTPS/443)을 수행합니다.

## 4. 아키텍처 설계 시 주요 고려사항
* **보안성 (Security):** 모든 외부 요청은 Ingress를 통해서만 들어오며, Backend 파드는 ClusterIP로 보호되는 2-Tier 보안 구조를 채택했습니다.
* **플랫폼 호환성 (ARM64):** 모든 이미지를 `linux/arm64` 아키텍처로 통일하여 M5 환경 호환성 문제를 원천 차단했습니다.

---

## 5. API 명세 및 데이터 흐름 (API & Data Flow)

본 애플리케이션은 확장성을 고려하여 RDBMS를 배제하고 외부 AI 및 K8s 내부 API와의 통신을 중심으로 데이터를 처리합니다.

### 5-1. API Specification
| Method | Endpoint | Description |
| :--- | :--- | :--- |
| **GET** | `/api/health` | K8s Liveness/Readiness 헬스체크 |
| **GET** | `/api/status` | 파드 메트릭 및 무드등 상태 조회 |
| **POST** | `/api/fortune` | AI 운세 생성 요청 |

### 5-2. Stateless Data Flow (ERD 대체)

**📤 [Client ➡️ Backend] Fortune Request Payload**
  ```json
    "name": "홍길동",
    "birthday": "1990-01-01",
    "birth_time": "14:00",
    "role": "백엔드"
  ```
**🔄 Backend Internal Process**
1. **Metrics API 호출:** ServiceAccount 토큰을 사용하여 K8s 내부 `metrics.k8s.io` 리소스 조회.
2. **Gemini API 호출:** 수신한 Payload에 페르소나 컨텍스트 주입 후 전송.

**📥 [Backend ➡️ Client] Fortune Response Payload**
  ```json
    "name": "홍길동",
    "role": "백엔드",
    "has_time": true,
    "fortune": "오늘의 배포운: 별 5개... \n## PART 2\n재물운: 오늘은...",
    "pod": "fortune-backend-5d4f9b-xxxx"
  ```
---

## 💡 6. Architectural Decisions & Trade-offs (아키텍처적 의사결정)

본 프로젝트는 사용자 경험(UX)을 위해 '로그인 및 사주 보관함' 기능을 제공하지만, 백엔드에는 데이터베이스(DB)를 연결하지 않고 프론트엔드의 `localStorage`를 활용하는 하이브리드 상태 관리 방식을 채택했습니다. 이러한 설계(Trade-off)의 이유는 다음과 같습니다.

**1. 핵심 인프라 검증(PoC)에 자원 집중**

본 프로젝트의 최우선 목표는 '앱의 완성도'가 아니라 K8s 환경에서의 **L7 트래픽 라우팅, 오토스케일링(HPA), 그리고 GitOps 기반의 자동화 배포 검증**입니다. DB 스키마 설계와 관리에 에너지를 분산시키기보다, MVP(최소 기능 제품) 수준에서 인프라 코어 기능의 동작을 시각적으로 증명하는 데 집중했습니다.

**2. 무상태성(Stateless) 유지를 통한 K8s 유연성 극대화**

클러스터 내부에 DB(StatefulSet)를 배치하면 데이터 영속성(Persistent Volume) 관리가 필요해져 아키텍처가 무거워집니다. 현재의 무상태(Stateless) 백엔드 구조는 파드(Pod)를 언제든 죽이고 살려도 데이터 유실 부담이 없습니다. 이는 K8s의 다이내믹한 스케일링(Scale-out)과 자가 치유(Self-healing)를 제약 없이 시연할 수 있는 최적의 테스트베드를 제공합니다.

**3. 제한된 온프레미스 리소스(VM) 최적화**

호스트 PC 환경 내 가상 머신(VM)으로 마스터/워커 노드와 CI/CD 서버를 모두 구동하는 제한된 온프레미스 환경입니다. 리소스 최적화를 위해 무거운 DB 컨테이너를 과감히 덜어내고, 상태 관리의 책임을 클라이언트 브라우저 분산 캐시(`localStorage`)로 위임하여 서버 부하를 제로(0)로 만들었습니다.