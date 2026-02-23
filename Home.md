# 🔮 Project: Kube-Fortune

> **개발자를 위한 AI 운세 & 인프라 무드등 대시보드**
> 
온프레미스 Kubernetes 환경에서 MSA 기반 웹 애플리케이션을 구축하고, GitOps 파이프라인과 외부 AI API(Gemini) 연동을 통해 하이브리드 클라우드 아키텍처를 구현한 프로젝트입니다.

## 1. 프로젝트 개요 (Overview)

Kube-Fortune은 표면적으로는 클러스터의 상태를 유머러스하게 시각화하여 개발자들에게 소소한 즐거움을 제공하는 가벼운 웹 애플리케이션입니다. 하지만 이를 지탱하는 인프라는 실제 엔터프라이즈(Enterprise) 환경의 아키텍처 요구사항을 반영하여 설계되었습니다.

최근 IT 업계에서는 시스템의 한 부분에서 발생한 오류가 전체 서비스 마비로 이어지는 '도미노 장애' 현상이 큰 화두가 되고 있습니다. 장애 반경(Blast Radius)을 최소화하는 것이 인프라 설계의 핵심 과제로 떠오름에 따라, 본 프로젝트는 다음과 같은 해결책을 적용했습니다.

* **관심사 분리와 논리적 격리:** 프론트엔드(React)와 백엔드(Flask) 중 한 곳이 다운되어도 서로 영향을 주지 않도록 마이크로서비스 구조로 분리했으며, 클러스터 내 다른 인프라 리소스와의 간섭을 원천 차단하기 위해 `fortune-ns`라는 전용 네임스페이스에 완전히 격리하여 배포했습니다.
* **휴먼 에러 방지와 배포 일관성:** 운영자의 수동 개입으로 인한 설정 불일치(Config Drift)를 막기 위해, 코드 변경부터 K8s 인프라 반영까지 사람의 개입이 없는 완전한 GitOps(ArgoCD) 자동화 파이프라인을 구축했습니다.
* **안전한 외부 연동:** 보안이 중요한 폐쇄망(Private) 내부의 파드가 외부 Public AI API와 통신할 때 발생할 수 있는 취약점을 고려하여, 안전한 하이브리드 통신 환경을 설계했습니다. 

## 2. 기획 의도 및 핵심 목표 (Core Objectives)

MSP 솔루션 아키텍트 관점에서 다음 5가지 핵심 인프라 기술을 검증하고 구현하는 데 목적을 두었습니다.

1. **모니터링의 시각화 (Observability):** Metrics Server를 통해 파드의 CPU/Memory 데이터를 수집하고, 이를 직관적인 상태 메시지로 변환하여 대시보드에 구현.
2. **하이브리드 네트워크 (Connectivity):** Ingress를 통한 외부 트래픽 유입(Inbound) 제어 및 K8s 파드에서 외부 AI API로의 아웃바운드(Outbound) 라우팅 설계.
3. **CI/CD 및 GitOps (Automation):** GitLab Runner(Docker Executor)와 ArgoCD를 연계한 무중단 배포 파이프라인 완성.
4. **아키텍처 호환성 (ARM64 Compatibility):** MacBook M5(Apple Silicon) 환경의 제약을 극복하고, 멀티 아키텍처(linux/arm64) 도커 이미지 빌드 및 클러스터 프로비저닝 능력 입증.
5. **고가용성 및 장애 대응 (High Availability):** 파드 분산 배치 및 노드 강제 종료 테스트를 통한 시스템의 자가 치유(Self-Healing) 능력 검증.

## 3. 주요 서비스 및 화면 구성 (Features & UI)

본 애플리케이션은 파드의 무상태(Stateless) 아키텍처를 완벽하게 유지하면서도 사용자 경험(UX)을 극대화하기 위해 다음과 같이 구성했습니다.
화면은 크게 4가지 주요 구역으로 나뉘어 인프라의 상태와 비즈니스 로직을 동시에 보여줍니다.

* **🚪 [Entry] 가상 로그인 (Mock Login):** 서비스 최초 접속 시 닉네임을 입력받는 모달입니다. K8s 백엔드에 DB를 두지 않고 프론트엔드의 `localStorage`를 활용하여 브라우저에 세션을 캐싱함으로써, 무상태 서버 아키텍처를 훼손하지 않으면서도 개인화된 경험을 제공합니다.
* **💻 [Main] 탭 기반 사주풀이 & 보관함:** 화면 중앙은 사용자 재방문율을 높이기 위해 두 개의 탭으로 분리했습니다.
  * **✨ 새 운세 보기 (Progressive Disclosure UI):** 초기 화면에는 '오늘의 운세'와 '오늘의 사주'만 보여주어 사용자의 시각적 피로도를 낮춥니다. 스크롤 하단에 위치한 **'🌟 2026년 프리미엄 올해 총운 보기'** 버튼을 클릭하면, 숨겨져 있던 장문의 고급 운세가 화려한 애니메이션과 함께 해금(Unlock)되도록 설계했습니다. 이는 추후 상용 서비스에서 과금(Monetization)을 유도할 때 사용하는 '점진적 정보 공개' UX 패턴을 기술적으로 구현한 것입니다.
  * **💾 내 사주 보관함:** 사용자가 '저장하기'를 누른 운세 카드들이 로컬 캐시에 저장되어 리스트 형태로 나열됩니다. K8s 백엔드의 무상태성(Stateless)을 훼손하지 않으면서 개인화된 경험을 제공합니다.
* **🚥 [Header] 인프라 무드등 (Infra Mood Lamp):** K8s API를 호출하여 현재 응답 중인 파드의 CPU 상태(millicores)를 파악하고, 상태에 따라 다른 이모지와 텍스트("서버가 월급 루팡 중입니다 💤" 등)를 시각적으로 표시합니다.
* **⚖️ [Footer] 로드밸런싱 시각화 (LB Badge):** 사용자 접속 시 응답을 처리한 실제 파드의 호스트명(Hostname)을 배지 형태로 실시간 출력하여, K8s Service의 Round-Robin 라우팅을 증명합니다.
## 4. 기술 스택 (Tech Stack)

| Category | Technology Stack | Description |
| :--- | :--- | :--- |
| **Infrastructure** | K8s (kubeadm), Docker, Metrics Server | ARM64 온프레미스 클러스터 |
| **CI/CD (GitOps)** | GitLab CE, GitLab Runner, ArgoCD, Helm | 소스 관리, 빌드, K8s 리소스 동기화 |
| **Network & Security** | Ingress-Nginx, K8s Secret, ConfigMap | L7 라우팅, 암호화 보관 및 변수 주입 |
| **Application (MSA)** | React.js (Vite), Python (Flask) | 무상태 프론트엔드 및 API 중계 백엔드 |
| **External Service** | Google Gemini API | 하이브리드 연동을 통한 AI 텍스트 생성 |

## 5. 📚 프로젝트 문서 목차 (Wiki Index)

상세한 구축 과정과 아키텍처 설계 내용은 아래 링크를 통해 확인하실 수 있습니다.

1. [🛠️ Tech Stack & Decisions (기술 스택 및 선정 배경)](Tech-Stack-and-Decisions)
2. [🏛️ Architecture (아키텍처 설계 및 트래픽/데이터 흐름)](Architecture)
3. [🖥️ Infrastructure Setup (클러스터 구성 및 환경 명세)](Infrastructure-Setup)
4. [🚀 CI/CD Pipeline (배포 자동화 및 GitOps)](CI-CD-Pipeline)
5. [🔥 Troubleshooting (문제 해결 및 회고)](Troubleshooting)

*Architect & Developer: 김태승*