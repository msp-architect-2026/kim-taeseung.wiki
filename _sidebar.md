### 📚 Kube-Fortune Wiki

* **[🏠 Home](Home)**
  * [프로젝트 개요 및 핵심 목표](Home#1-프로젝트-개요-overview)
  * [주요 기능 및 UX/UI 구성](Home#3-주요-서비스-및-화면-구성-features--ui)

* **[🛠️ Tech Stack & Decisions](Tech-Stack-and-Decisions)**
  * [핵심 기술 스택 요약](Tech-Stack-and-Decisions#tech-stack)
  * [인프라 (ARM64 & Containerd)](Tech-Stack-and-Decisions#1-인프라-및-컨테이너-오케스트레이션-infrastructure)
  * [MSA, DB 영속성 및 AI 선정 배경](Tech-Stack-and-Decisions#4-애플리케이션-아키텍처-application-msa)

* **[🏛️ Architecture](Architecture)**
  * [전체 시스템 K8s 아키텍처 도면](Architecture#1-전체-시스템-아키텍처-도면)
  * [네트워크 및 트래픽 흐름(Traffic Flow)](Architecture#3-네트워크-및-트래픽-흐름-traffic-flow)
  * [API 명세 및 DB 스키마 설계](Architecture#5-api-명세-및-데이터베이스-스키마-api--database-schema)
  * [Stateful K8s 의사결정 (Trade-offs)](Architecture#💡-6-architectural-decisions--trade-offs-아키텍처적-의사결정)

* **[🖥️ Infrastructure Setup](Infrastructure-Setup)**
  * [VM 프로비저닝 및 노드 명세표](Infrastructure-Setup#2-노드-명세표-inventory)
  * [Kubeadm 설정 및 CNI(Flannel) 구성](Infrastructure-Setup#3-클러스터-프로비저닝-주요-설정)

* **[🚀 CI/CD Pipeline](CI-CD-Pipeline)**
  * [파이프라인 아키텍처 전체 흐름](CI-CD-Pipeline#1-전체-파이프라인-아키텍처-pipeline-flow)
  * [GitLab Runner 기반 DinD 이미지 빌드](CI-CD-Pipeline#2-continuous-integration-ci-gitlab-runner)
  * [ArgoCD 기반 선언적 GitOps 자동화](CI-CD-Pipeline#3-continuous-deployment-cd-argocd-기반-gitops)

* **[🔥 Troubleshooting](Troubleshooting)**
  * [AI API 토큰 한계 및 프롬프트 누수 방어](Troubleshooting#🚨-issue-1-ai-응답-잘림truncation-및-ui-렌더링-실패-현상)
  * [폐쇄망 BuildKit 인증 및 HTTPS 장애 극복](Troubleshooting#🚨-issue-2-온프레미스-dind-환경의-buildkit-레지스트리-인증-및-https-통신-거부-장애)
  * [GitOps 선언적 배포와 Secret 보안 충돌 해결](Troubleshooting#🚨-issue-4-gitops-선언적-배포-원칙과-secret-보안-관리의-충돌-해결)
  * [Containerd 403 장애 및 CNI 레이스 컨디션](Troubleshooting#🚨-issue-6-containerd-보안-정책-충돌-및-imagepull-인증-에러-403-forbidden)