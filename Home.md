# 🔮 Project: Kube-Fortune

> **개발자를 위한 AI 운세 & 인프라 무드등 대시보드**
>
> 온프레미스 Kubernetes(ARM64) 환경에서 MSA 기반 웹 애플리케이션을 구축하고, GitOps 파이프라인, 외부 AI API(Gemini) 연동, 그리고 **K8s Persistent Volume(데이터 영속성)** 기술을 통해 하이브리드 클라우드 아키텍처를 구현한 프로젝트입니다.

---

## 1. 프로젝트 개요 (Overview)

Kube-Fortune은 표면적으로는 클러스터의 상태를 유머러스하게 시각화하여 개발자들에게 소소한 즐거움을 제공하는 가벼운 웹 애플리케이션입니다. 하지만 이를 지탱하는 인프라는 실제 엔터프라이즈(Enterprise) 환경의 아키텍처 요구사항을 반영하여 설계되었습니다.

* **관심사 분리와 논리적 격리:** 프론트엔드, 백엔드, 데이터베이스(MySQL)가 한 곳이 다운되어도 서로 영향을 주지 않도록 마이크로서비스 구조로 분리했으며, `kube-fortune` 전용 네임스페이스에 완전히 격리하여 배포했습니다.
* **휴먼 에러 방지와 배포 일관성:** 코드 변경부터 K8s 인프라 반영까지 사람의 개입이 없는 완전한 GitOps(ArgoCD) 자동화 파이프라인을 구축했습니다.
* **데이터 영속성 확보 (Stateful):** 휘발성 컨테이너의 한계를 극복하기 위해 K8s PV(Persistent Volume)와 PVC를 도입하여 파드가 재시작되더라도 사용자 데이터가 유실되지 않는 견고한 스토리지를 구축했습니다.
* **고가용성 및 운영 자동화:** MetalLB LoadBalancer 도입으로 노드 장애 시에도 서비스가 중단되지 않는 구조를 갖추고, Ansible Playbook으로 노드 복구 프로세스를 자동화했습니다.

---

## 2. 기획 의도 및 핵심 목표 (Core Objectives)

MSP 솔루션 아키텍트 관점에서 다음 6가지 핵심 인프라 기술을 검증하고 구현하는 데 목적을 두었습니다.

1. **상태 관리 및 영속성 (Stateful Workload):** PV/PVC를 활용한 클러스터 내부 RDBMS(MySQL) 구축 및 데이터 생명주기 관리.
2. **모니터링의 시각화 (Observability):** Metrics Server를 통해 파드의 CPU/Memory 데이터를 수집하고 시각화.
3. **하이브리드 네트워크 (Connectivity):** Ingress + MetalLB LoadBalancer를 통한 트래픽 제어 및 외부 AI API와의 안전한 통신 라우팅.
4. **아키텍처 호환성 (ARM64 Compatibility):** ARM64 환경의 제약을 극복하고 멀티 아키텍처 이미지 배포.
5. **CI/CD 및 GitOps (Automation):** GitLab Runner와 ArgoCD를 연계한 무중단 배포 파이프라인 완성.
6. **고가용성 및 장애 복구 (HA & Failover):** 파드/노드 레벨 장애 시나리오를 직접 유발하여 K8s Self-Healing 메커니즘 및 자동 복구 동작을 실제 환경에서 검증.

---

## 3. 아키텍처 특징 (Architecture Highlights)

* **완전한 GitOps 파이프라인:** `git push` 한 번으로 GitLab CI가 Docker 이미지를 빌드하고 커밋 해시 태그를 부여합니다. ArgoCD가 Git 변경을 감지하여 K8s 클러스터에 자동 배포하며, Self-Heal 옵션으로 수동 변경도 자동 복구됩니다.
* **온프레미스 LoadBalancer:** MetalLB를 도입하여 클라우드 없이도 LoadBalancer 타입 Service를 사용할 수 있습니다. VIP(192.168.64.100)를 Ingress-Nginx에 할당하여 특정 노드가 다운되어도 동일한 진입점으로 서비스가 유지됩니다.
* **애플리케이션 레벨 성능 최적화:** DBUtils 커넥션 풀 도입으로 500명 동시 접속 환경에서 TPS 95% 향상(932 → 1,817 req/s), p90 응답시간 50% 감소(802ms → 403ms)를 달성했습니다.
* **운영 자동화:** Ansible Playbook으로 VM 재부팅 후 클러스터 복구(노드 재조인, ArgoCD 파드 재시작 등)를 단일 명령어로 처리합니다.

---

## 4. 기술 스택 (Tech Stack)

| Category | Technology Stack | Description |
| :--- | :--- | :--- |
| **Infrastructure** | K8s (kubeadm), Docker, Metrics Server, Ansible | ARM64 온프레미스 클러스터 및 운영 자동화 |
| **Network** | Ingress-Nginx, MetalLB, K8s Secret, ConfigMap | L7 라우팅, 온프레미스 LoadBalancer, 암호화 보관 |
| **CI/CD (GitOps)** | GitLab CE, GitLab Runner, ArgoCD | 소스 관리, 빌드, K8s 리소스 동기화 |
| **Application (MSA)** | React.js (Vite), Python (Flask), DBUtils | 프론트엔드, API 백엔드, DB 커넥션 풀 |
| **Database & Storage** | MySQL 8.0, K8s PV / PVC | 사용자 데이터 영구 저장 (Stateful) |
| **External Service** | Google Gemini API | 하이브리드 연동을 통한 AI 텍스트 생성 |
| **Testing** | k6 | 부하 테스트 및 성능 검증 |

---

## 5. 주요 서비스 및 화면 구성 (Features & UI)

화면은 크게 4가지 주요 구역으로 나뉘어 인프라의 상태와 비즈니스 로직을 동시에 보여줍니다.

* **🚪 [Entry] 닉네임 기반 로그인:** 서비스 최초 접속 시 닉네임을 입력받아 MySQL 데이터베이스(`users` 테이블)에 등록/조회하는 세션입니다.
* **💻 [Main] 탭 기반 사주풀이 & 보관함:**
  * **✨ 새 운세 보기 (Progressive Disclosure UI):** 초기 화면에는 기본 운세만 보여주고, **'✨ 오늘의 프리미엄 사주 풀이 보기'** → **'🌟 2026년 프리미엄 올해 총운 보기'** 버튼을 순차적으로 클릭하여 고급 운세를 단계적으로 해금(Unlock)하는 '점진적 정보 공개' UX 패턴을 구현했습니다.
  * **💾 내 사주 보관함 (DB 연동):** 사용자가 저장한 운세 카드가 클러스터 내부의 MySQL(`fortunes` 테이블)에 영구 저장되며, 다른 기기에서 접속해도 닉네임만으로 데이터를 불러올 수 있습니다.
* **🚥 [Header] 인프라 무드등 (Infra Mood Lamp):** K8s API를 호출하여 파드의 CPU 상태(millicores)를 파악하고 시각적 이모지로 대시보드화합니다.
* **⚖️ [Footer] 로드밸런싱 시각화 (LB Badge):** 사용자 접속 시 응답을 처리한 실제 백엔드 파드의 호스트명(Hostname)을 실시간 출력하여 K8s 라우팅을 증명합니다.

---

## 6. 📚 프로젝트 문서 목차 (Wiki Index)

1. [🛠️ Tech Stack & Decisions (기술 스택 및 선정 배경)](Tech-Stack-and-Decisions)
2. [🏛️ Architecture (아키텍처 설계 및 트래픽/데이터 흐름)](Architecture)
3. [🖥️ Infrastructure Setup (클러스터 구성 및 환경 명세)](Infrastructure-Setup)
4. [🚀 CI/CD Pipeline (배포 자동화 및 GitOps)](CI-CD-Pipeline)
5. [🔥 Troubleshooting (문제 해결 및 회고)](Troubleshooting)
6. [📈 Scenario & Testing (시스템 시나리오 및 검증)](Scenario-and-Testing)
7. [⚡ Performance Improvement (성능 개선 기록)](Performance-Improvement)
8. [📝 Meetings & Feedback (회의록 및 피드백)](Meetings-and-Feedback)
