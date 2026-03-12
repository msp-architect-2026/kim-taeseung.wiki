# 🔮 Project: Kube-Fortune

> Kube-Fortune 프로젝트가 단순한 아이디어에서 출발해 엔터프라이즈급 인프라 아키텍처로 완성되기까지의 **모든 기술적 의사결정, 아키텍처 도면, 그리고 치열했던 트러블슈팅의 기록**을 담고 있는 공간입니다.

프로젝트의 요약된 정보와 핵심 성과는 [README](../)에서 확인하실 수 있으며, 본 위키에서는 각 엔지니어링 단계별 상세한 딥다이브(Deep-dive) 문서를 제공합니다.

---

## 🗺️ 문서 안내 (Wiki Index)

원하시는 주제를 클릭하여 상세한 엔지니어링 기록을 확인해 보세요.

### 기획 및 서비스 소개 (Project Story)
* **[🎯 Project Story & Features](Project-Story-and-Features):** 단순한 새로고침(F5)을 막기 위한 인프라 무드등부터, 트래픽 라우팅을 증명하는 LB 배지까지 Kube-Fortune이 탄생하게 된 기획 의도와 6대 핵심 기술 목표를 소개합니다.

### 설계 및 환경 구성 (Design & Setup)
* **[🛠️ Tech Stack & Decisions](Tech-Stack-and-Decisions):** 클릭 몇 번으로 끝나는 클라우드(EKS) 대신 온프레미스 `kubeadm`을 선택한 이유, 무거운 Docker 대신 `containerd`를 도입한 이유 등 아키텍트로서의 치열한 기술 선정 배경을 다룹니다.
* **[🏛️ Architecture](Architecture):** 프론트엔드부터 DB까지의 트래픽 흐름, L7 라우팅 구조, API 명세, 그리고 휘발성 컨테이너 환경에서 K8s PV를 통해 상태(Stateful)를 유지한 진화 과정을 도면과 함께 설명합니다.
* **[🖥️ Infrastructure Setup](Infrastructure-Setup):** UTM 가상화(ARM64) 환경에서 마스터/워커 노드를 논리적으로 분리하고, Flannel CNI를 통해 바닥부터 클러스터를 프로비저닝한 환경 명세서입니다.

### 자동화 및 성능 최적화 (Automation & Optimization)
* **[🚀 CI/CD Pipeline](CI-CD-Pipeline):** Kubeconfig 노출 위험을 없앤 ArgoCD(Pull 방식)의 도입과, 폐쇄망 내부에서 ARM64 호환 이미지를 자체 빌드하는 GitLab Runner(DinD) 기반의 무중단 배포 파이프라인 구조를 파헤칩니다.
* **[⚡ Performance Improvement](Performance-Improvement):** DB 커넥션 풀 도입을 통한 백엔드 성능 최적화(TPS 95% 향상)부터, AI 응답 품질 강화와 데이터 정밀도(UX) 향상까지 아키텍트 관점에서 시스템의 성능과 서비스 품질을 동시에 끌어올린 기록입니다.
### 검증 및 문제 해결 (Testing & Troubleshooting)
* **[📈 Scenario & Testing](Scenario-and-Testing):** 파드 삭제부터 워커 노드 셧다운까지의 K8s HA 장애 복구 시나리오와, k6를 활용해 HPA 자동 스케일 아웃 동작을 정량적으로 입증한 부하 테스트 리포트입니다.
* **[🔥 Troubleshooting](Troubleshooting):** AI 프롬프트 누수, BuildKit 인증 장애, 노드 재부팅 시 발생한 CNI 네트워크 데드락 등 인프라 구축 중 마주친 치명적인 에러들과 이를 근본적으로 해결한 회고록입니다.

### 의사결정 및 피드백 (Decisions & Feedback)
* **[📝 Meetings & Feedback](Meetings-and-Feedback):** 멘토링과 주간 회의를 통해 받은 날카로운 피드백들(DR 대비, 부하 테스트 타겟 재조정 등)을 실제 아키텍처에 어떻게 반영하며 시스템을 고도화했는지 보여주는 성장 일지입니다.

### 최종 프로젝트 회고 및 향후 비전 (Retrospective & Vision)
* **[🌟  Retrospective & Vision](Retrospective-and-Vision):** 온프레미스 인프라 환경에서 부하 테스트와 K8s 장애 복구를 직접 부딪히며 겪었던 치열한 엔지니어링 회고가 담겨 있습니다. 기술적인 완성을 넘어, 이 서비스가 실제로 어떻게 쓰일 수 있을지 방향성을 고민한 향후 비전 기록입니다.