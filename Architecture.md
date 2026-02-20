# 🏛️ Architecture (아키텍처 설계 및 트래픽 흐름)

Kube-Fortune 프로젝트는 시스템의 확장성과 유지보수성을 극대화하기 위해 **관심사 분리(Separation of Concerns)** 원칙을 철저히 준수한 MSA(Microservices Architecture) 구조로 설계되었습니다. 

---

## 1. 전체 시스템 아키텍처 도면
*<img width="1201" height="761" alt="Kube-Fortune Architecture Topology" src="https://github.com/user-attachments/assets/14dce592-f724-407a-889b-5437007e94bb" />*
> **[도면 설명]** K8s 클러스터 내부 논리적 구조와 외부 Public 망(Gemini API)과의 통신 흐름을 나타낸 전체 구성도입니다.

---

## 2. MSA (Microservices Architecture) 구조 상세
본 애플리케이션은 `fortune-ns`라는 독립된 네임스페이스 내에 배포되며, 프론트엔드와 백엔드가 철저히 분리되어 동작합니다.

### 🎨 Frontend Layer (React.js)
- **역할:** 사용자에게 직관적인 UI(운세 입력 폼, 결과 카드, 실시간 서버 상태 무드등)를 제공합니다.
- **특징:** Nginx 기반으로 정적 리소스를 서빙하며, **무상태(Stateless)** 컨테이너로 동작하여 트래픽 증가 시 유연한 스케일링(Scale-out)이 가능하도록 설계되었습니다.

### ⚙️ Backend Layer (Python Flask)
- **역할:** 핵심 비즈니스 로직을 처리하는 API 중계 서버입니다.
- **특징:** 1. 사용자의 입력을 받아 최적화된 프롬프트를 구성하고, 외부 AI API(Gemini)와 통신합니다.
  2. 클러스터 내부의 K8s API를 호출하여 현재 파드의 리소스(CPU 등) 상태를 수집한 뒤 프론트엔드로 전달합니다.

---

## 3. 네트워크 및 트래픽 흐름 (Traffic Flow)
데이터가 사용자로부터 출발하여 클러스터 내부를 거쳐 외부 AI에 도달하기까지의 과정을 3단계로 정의했습니다.

### 📥 3-1. Inbound Traffic (사용자 요청 유입)
- 사용자의 모든 웹 요청(HTTP/80)은 클러스터의 단일 진입점인 Ingress Controller (Nginx)로 들어옵니다.
- Ingress는 **경로 기반 라우팅(Path-based Routing)**을 수행합니다.
  - 루트 경로 (`/`) ➡️ `Frontend Service` 로 트래픽 라우팅
  - API 경로 (`/api`) ➡️ `Backend Service` 로 트래픽 라우팅

### 🔄 3-2. Internal Communication (클러스터 내부 통신)
- **리소스 모니터링:** Backend 파드는 자신에게 부여된 **서비스 계정(ServiceAccount)** 권한을 사용하여 K8s API Server(`Metrics Server`)를 호출하고 노드/파드 상태 정보를 가져옵니다.
- **보안 및 설정 주입:**
  - `K8s Secret`: 외부에 절대 노출되어서는 안 되는 API Key(Gemini) 등의 민감 데이터를 암호화하여 파드에 안전하게 주입합니다.
  - `ConfigMap`: 애플리케이션의 구동 환경 변수(포트 번호, 타임아웃 설정 등)를 관리하여 이미지의 재빌드 없이 설정을 변경할 수 있도록 구성했습니다.

### 📤 3-3. Outbound Traffic (외부 API 호출)
- Backend 파드는 사주풀이 결과 생성을 위해 외부망(Public Internet)에 위치한 **Google Gemini API**로 통신을 시도합니다.
- NAT(Network Address Translation) 환경을 거쳐 안전한 암호화 통신(HTTPS/443)으로 요청을 보내고 결과를 응답받아 클러스터 내부로 반환합니다.

---

## 4. 아키텍처 설계 시 주요 고려사항
* **보안성 (Security):** 모든 외부 요청은 Ingress를 통해서만 들어오며, Backend 파드는 `ClusterIP` 타입의 서비스로 묶여 있어 외부에서 직접 접근할 수 없는 2-Tier 보안 구조를 채택했습니다.
* **플랫폼 호환성 (ARM64):** 애플리케이션 및 인프라 구성 요소(Metrics Server 등)의 이미지를 모두 `linux/arm64` 아키텍처로 통일하여 호환성 문제를 원천 차단했습니다.