# 🚀 CI/CD Pipeline (배포 자동화 및 GitOps)

본 프로젝트는 애플리케이션의 빌드부터 쿠버네티스 클러스터 배포까지의 전 과정을 자동화하여, **휴먼 에러(Human Error)를 원천 차단하고 인프라의 멱등성(Idempotency)을 보장**하는 것을 목표로 합니다. 

운영자가 수동으로 스크립트를 실행하거나 `kubectl` 명령어를 직접 입력하는 기존 방식은 설정 불일치(Config Drift)를 유발하기 쉽습니다. 이를 원천적으로 해결하기 위해 **GitLab CI**를 통한 지속적 통합(CI)과 **ArgoCD**를 활용한 선언적 GitOps(CD) 파이프라인을 구축했습니다.

---

## 1. 전체 파이프라인 아키텍처 (Mono Repo Flow)

<img width="711" height="381" alt="cicd drawio" src="https://github.com/user-attachments/assets/f9e39333-8c23-40d0-8a46-50232fefaf23" />

본 프로젝트는 소스 코드와 K8s 매니페스트를 별도로 분리하지 않고 하나의 저장소에서 관리하는 **Mono Repo** 아키텍처를 채택하여 관리 포인트를 일원화했습니다.

> **[도면 설명]**
> * **GitLab Repo:** 소스 코드와 배포용 매니페스트(`k8s/deployment.yaml`)를 함께 품고 있는 Mono Repo입니다.
> * **Private Registry:** 클러스터 외부(`192.168.64.20:5050`)에 구축된 사설 레지스트리로, CI 파이프라인이 빌드한 ARM64 이미지를 안전하게 보관합니다.
> * **K8s Cluster:** ArgoCD가 변경을 감지하면 `kube-fortune` 전용 네임스페이스에 무중단(Rolling Update) 방식으로 안전하게 파드를 배포합니다.

### 💡 의사결정 배경 (Why Mono Repo?)
별도의 Manifest 전용 저장소를 운영하는 **Poly Repo** 방식은 저장소 간 권한 관리와 동기화 복잡도가 높아, 팀과 인프라 규모가 제한적인 본 프로젝트 환경에서는 오히려 운영 부담이 커질 수 있습니다. 

따라서 Mono Repo를 선택함으로써 **코드 변경과 배포 매니페스트 변경 이력을 단일 커밋 히스토리에서 직관적으로 추적**할 수 있도록 설계했습니다. 또한, CI 파이프라인이 같은 저장소 안에서 이미지 태그를 직접 수정하고 커밋하는 구조를 통해 파이프라인의 복잡도를 크게 낮추고 민첩성을 확보했습니다.

---

## 2. Continuous Integration (CI): GitLab Runner

개발자가 코드를 수정하고 단일 원격 저장소에 Push하면, GitLab CI 파이프라인이 자동으로 트리거되어 빌드를 시작합니다.

### 🛠️ 핵심 구현 사항: 온프레미스 ARM64 독립 빌드 환경
온프레미스 클러스터가 ARM64 아키텍처 기반으로 구축되어 있으므로, 도커 이미지 역시 외부의 x86 기반 퍼블릭 CI가 아닌 내부 환경에 맞춰 빌드되어야 했습니다.

* **GitLab Runner 구성 (DinD):** 클러스터 외부에 독립된 가상 머신(`192.168.64.20`)을 프로비저닝하고, **Docker Executor (Privileged 모드)** 기반의 Runner를 구성했습니다. 이를 통해 컨테이너 내부에서 또 다른 컨테이너 이미지를 구워내는 DinD(Docker-in-Docker) 환경을 완벽하게 구축했습니다.
* **파이프라인 단계 (Stages):**
  1. **Build:** 프론트엔드(React)와 백엔드(Flask) 소스 코드를 바탕으로 `linux/arm64` 플랫폼 타겟의 Docker 이미지를 자체 빌드합니다.
  2. **Push:** 빌드된 이미지를 고유한 태그(Git Commit SHA)와 함께 내부망의 GitLab Private Container Registry에 안전하게 업로드합니다.
  3. **Update Manifest (GitOps Bridge):** 새로운 이미지 태그가 Registry에 등록되면, CI Runner가 동일한 Git 저장소 내에 있는 매니페스트 파일(`k8s/deployment.yaml` 등)의 이미지 버전을 `sed` 명령어로 직접 수정합니다. 이후 변경된 파일을 저장소에 자동 커밋(Commit)하여 CD 파이프라인으로 트리거를 넘깁니다.

---

## 3. Continuous Deployment (CD): ArgoCD 기반 GitOps

기존의 전통적인 CI/CD는 CI 서버가 K8s 클러스터에 직접 접근하여 명령을 내리는 'Push 방식'을 주로 사용했습니다. 하지만 이는 클러스터의 핵심 인증 정보(Kubeconfig)가 외부 CI 서버에 노출되는 **치명적인 보안 취약점**을 낳습니다.

이를 해결하기 위해 K8s 내부에서 상주하며 외부 Git 저장소의 상태를 감시하고 안전하게 끌어오는 **'Pull 방식'의 GitOps 에이전트, ArgoCD**를 전격 도입했습니다.

### 🔄 핵심 작동 원리 (The GitOps Way)
* **유일한 상태 기준점 (Single Source of Truth):** 소스 코드와 K8s 매니페스트가 공존하는 Mono Repo 환경에서, K8s 클러스터가 어떤 상태여야 하는지(Desired State)에 대한 모든 선언적 정의는 오직 Git 저장소의 매니페스트 디렉토리에만 기록됩니다.
* **상태 동기화 (Auto Sync):** ArgoCD는 주기적으로 Git 저장소를 폴링(Polling)합니다. CI 파이프라인의 `sed` 명령어에 의해 `deployment.yaml`의 이미지 태그가 변경되면, ArgoCD는 현재 클러스터의 상태(Live State)와 Git의 상태(Desired State)가 불일치(OutOfSync)함을 즉각 감지합니다.
* **자동 롤링 업데이트 (Automated Rolling Update):** 불일치가 감지되면 ArgoCD는 즉시 새로운 버전의 파드를 띄우고 기존 파드를 우아하게 종료(Graceful Shutdown)하는 무중단 배포를 자동으로 수행하여 두 상태를 일치(Synced)시킵니다.
* **자가 치유 (Self-Healing & Prune):** 누군가 실수로, 혹은 악의적으로 클러스터 내부에서 `kubectl delete pod` 등의 명령으로 인프라를 훼손하더라도 문제없습니다. ArgoCD의 `Self-Heal` 옵션이 이를 즉각 감지하고 Git에 정의된 정상 상태로 기본 Sync 주기(3분) 이내에 강제 복구시킵니다.

### 🛡️ 실무 적용 및 보안 최적화 (Practical Optimization)
* **Secret 보안 격리 (심층 방어 전략):** GitOps의 선언적 배포 원칙과 "민감 정보는 Git에 올리지 않는다"는 보안 원칙의 충돌을 해결하기 위해 두 가지 방어 레이어를 적용했습니다. 
  * **1차 방어:** `.gitignore`에 `k8s/**/secret.yaml`을 등록하여 민감 정보가 Git에 커밋되는 것을 원천 차단했습니다.
  * **2차 방어:** `argocd-app.yaml`에 `exclude: '**/secret.yaml'` 옵션을 명시하여, 누군가의 실수로 코드가 커밋되더라도 ArgoCD가 이를 배포 대상에서 완전히 격리하도록 이중으로 방어했습니다. (Gemini API Key와 MySQL 비밀번호 등은 `kubectl`을 통해 수동으로 안전하게 주입합니다.)
* **동기화 옵션 최적화:** 배포 매니페스트에 `CreateNamespace=true`와 `ApplyOutOfSyncOnly=true` 옵션을 선언하여, 초기 배포 시 네임스페이스 자동 생성의 편의성을 챙기고, 이후에는 변경된 리소스만 선택적으로 적용하도록 시스템 오버헤드를 줄이는 효율적인 배포 환경을 구성했습니다.

---
### 🔗 바로가기
[← 🖥️ Infrastructure Setup (클러스터 구성 및 환경 명세)](https://github.com/msp-architect-2026/kim-taeseung/wiki/Infrastructure-Setup) | [목록](Home) | [📋 Scenario & Testing (시스템 시나리오 및 검증) →](https://github.com/msp-architect-2026/kim-taeseung/wiki/Scenario-and-Testing)