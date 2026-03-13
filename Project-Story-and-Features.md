# 🎯 Project Story & Features (기획 의도 및 주요 서비스)

본 문서는 Kube-Fortune 프로젝트가 탄생하게 된 배경과, 사용자에게 제공하는 서비스적 가치, 그리고 화면 곳곳에 숨겨진 인프라 기술의 시각화 의도를 소개합니다.

---

## 💡 1. 기획 의도 (Why Kube-Fortune?)

단순한 포트폴리오를 넘어, 실제 사용자인 '동료 개발자들'과 시스템을 운영하는 **'아키텍트(본인)'** 모두에게 가치 있는 애플리케이션을 만들고자 했습니다.

* **🔮 개발자 맞춤형 사주풀이 (Healing):** 복잡한 개발과 아키텍처 구성에 지쳐 작업이 잘 풀리지 않을 때, 잠시 기분을 환기할 수 있는 장치가 필요했습니다. '버그', '배포', '커밋' 등 개발자 친화적인 용어로 풀어낸 AI 사주풀이를 통해, 머리 아픈 상황 속에서도 잠시나마 '피식' 웃을 수 있는 소소한 힐링을 제공하고자 했습니다.
* **🚥 인프라 무드등 (Visibility):** 웹 페이지 로딩이 길어지면 사용자들은 보통 원인을 찾기보다 무작정 새로고침(F5)을 연타하거나 브라우저를 껐다 켜곤 합니다. 이러한 답답한 UX를 개선하기 위해 "지금 서버가 얼마나 바쁜지 눈으로 확인해 보세요!"라는 방향을 제시하고자, 보이지 않는 인프라의 부하 상태를 시각적인 무드등으로 구현했습니다.
* **⚖️ LB 배지 (Proof of Concept):** 클러스터 내부에 구축한 로드밸런싱이 그저 설정 파일에만 존재하는 것이 아니라, 실제로 트래픽 라우팅을 완벽하게 분산하고 있음을 사용자 화면에 응답 파드의 이름(Hostname)으로 직접 노출하여 시각적으로 증명했습니다.

---

## 🛠️ 2. 핵심 인프라 목표 (Core Objectives)

위의 따뜻하고 재미있는 서비스들을 흔들림 없이 안정적으로 운영하기 위해, MSP 솔루션 아키텍트 관점에서 다음 6가지 핵심 엔터프라이즈 기술을 바닥부터 직접 구현하고 검증하는 것을 목표로 삼았습니다.

1. **상태 관리 및 영속성 (Stateful Workload):** PV/PVC를 활용한 클러스터 내부 RDBMS(MySQL) 구축 및 데이터 생명주기 완벽 관리
2. **모니터링의 시각화 (Observability):** Metrics Server를 통해 파드의 CPU/Memory 데이터를 수집하고 무드등 UI와 연동
3. **하이브리드 네트워크 (Connectivity):** L7 Ingress + MetalLB LoadBalancer를 통한 트래픽 제어 및 외부 AI API(Gemini)와의 안전한 통신 라우팅
4. **아키텍처 호환성 (ARM64 Compatibility):** 온프레미스 ARM64 가상화 환경의 제약을 극복한 멀티 아키텍처 이미지 선제적 빌드 및 배포
5. **CI/CD 및 GitOps (Automation):** GitLab Runner와 ArgoCD를 연계하여 휴먼 에러를 차단한 완전한 무중단 자동화 배포 파이프라인 완성
6. **고가용성 및 장애 복구 (HA & Failover):** 실제 파드 및 워커 노드 셧다운(Shutdown) 시나리오를 직접 유발하여 K8s Self-Healing 메커니즘과 노드 자동 복구 동작 검증

---

## ✨ 3. 주요 서비스 및 화면 구성 (Features & UI)

화면은 크게 4가지 주요 구역으로 나뉘어, 백엔드의 비즈니스 로직과 K8s 인프라의 실시간 상태를 동시에 보여줍니다.

### 🚪 [Entry] 닉네임 기반 가상 로그인
* 서비스 최초 접속 시 닉네임을 입력받아 내부 MySQL 데이터베이스(`users` 테이블)에 등록하고, 이후의 세션을 식별하는 관문 역할을 합니다.
  <img width="390" height="399" alt="로그인 화면" src="https://github.com/user-attachments/assets/4153c99f-fa4e-487a-9007-3b329038f9bb" />

### 💻 [Main] 탭 기반 사주풀이 & DB 보관함
* **점진적 정보 공개 (Progressive Disclosure UI):** 사용자의 인지 부하를 줄이기 위해 초기 화면에는 기본 운세만 보여줍니다. 이후 **'✨ 오늘의 프리미엄 사주 풀이 보기'** → **'🌟 2026년 프리미엄 올해 총운 보기'** 버튼을 순차적으로 클릭하도록 유도하여, 장문의 고급 AI 운세가 단계적으로 해금(Unlock)되는 UX 패턴을 구현했습니다.
 <img width="1073" height="1080" alt="탭 기반 사주 풀이" src="https://github.com/user-attachments/assets/d7a4ac21-c7d9-4f10-a4d5-0c22aaebc464" />

* **내 사주 보관함 (Stateful 연동):** 사용자가 발급받은 운세 카드는 클러스터 내부의 MySQL(`fortunes` 테이블)에 영구 저장됩니다. 쿠버네티스 파드가 삭제되거나 기기를 변경해도 닉네임만으로 언제든 데이터를 다시 불러올 수 있는 Stateful 아키텍처의 결과물입니다.
 <img width="1029" height="1036" alt="사주 보관함" src="https://github.com/user-attachments/assets/18a62d82-1e25-472a-8007-4f04f4841814" />

### 🚥 [Header] 인프라 무드등 (Infra Mood Lamp)
* 백엔드가 K8s API를 호출하여 파드의 실시간 CPU 사용량(millicores) 상태를 파악하고, 이를 대시보드 최상단에 직관적인 이모지(💤 쾌적, 👨‍💻 보통, 🔥 지연)로 대시보드화하여 보여줍니다.
 <img width="398" height="72" alt="cpu" src="https://github.com/user-attachments/assets/3e17fdc6-0f1f-4068-a8f1-a69ac338201c" />

### ⚖️ [Footer] 로드밸런싱 시각화 (LB Badge)
* 현재 사용자의 접속 응답을 처리한 실제 백엔드 파드의 고유 호스트명(예: `fortune-backend-fgx5k`)을 화면 하단에 실시간으로 출력합니다. 새로고침 시 배지의 이름이 바뀌는 것을 통해 K8s 라우팅이 정상 동작함을 증명합니다.
 <img width="382" height="54" alt="응답 파드" src="https://github.com/user-attachments/assets/0fa7d87b-00c9-4946-b25d-2e1ffb6e0158" />


---
### 🔗 바로가기
| [목록으로](Home) | [🛠️ Tech Stack & Decisions (기술 스택 및 선정 배경) →](https://github.com/msp-architect-2026/kim-taeseung/wiki/Tech-Stack-and-Decisions)