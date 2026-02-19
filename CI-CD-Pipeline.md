# 🚀 CI/CD Pipeline (배포 자동화 및 GitOps)

본 프로젝트는 애플리케이션의 빌드부터 쿠버네티스 클러스터 배포까지의 전 과정을 자동화하여, **휴먼 에러(Human Error)를 원천 차단하고 인프라의 멱등성(Idempotency)을 보장**하는 것을 목표로 합니다. 

운영자가 수동으로 스크립트를 실행하거나 `kubectl` 명령어를 직접 입력하는 기존 방식은 설정 불일치(Config Drift)를 유발하기 쉽습니다. 이를 해결하기 위해 **GitLab CI**를 통한 지속적 통합(CI)과 **ArgoCD**를 활용한 선언적 GitOps(CD) 파이프라인을 구축했습니다.

---

## 1. 전체 파이프라인 아키텍처 (Pipeline Flow)



전체 흐름은 크게 **[코드 빌드 및 패키징 (CI)]** 단계와 **[상태 동기화 및 배포 (CD)]** 단계로 분리되어 독립적으로 수행됩니다.

---

## 2. Continuous Integration (CI): GitLab Runner
개발자가 코드를 수정하고 원격 저장소에 Push하면, GitLab CI 파이프라인이 자동으로 트리거되어 다음 작업을 수행합니다.

### 🛠️ 핵심 구현 사항: ARM64 아키텍처 호환성 확보
온프레미스 클러스터가 ARM64 아키텍처 기반으로 구축되어 있으므로, 도커 이미지 역시 해당 환경에 맞춰 빌드되어야 합니다.

* **GitLab Runner 구성:** 클러스터 외부에 독립된 가상 머신(`192.168.64.20`)을 프로비저닝하고, **Docker Executor (Privileged 모드)** 기반의 Runner를 구성하여 컨테이너 내에서 컨테이너를 빌드(DinD, Docker-in-Docker)할 수 있는 환경을 마련했습니다.
* **파이프라인 단계 (Stages):**
  1. **Build:** 프론트엔드(React)와 백엔드(Flask) 소스 코드를 바탕으로 `linux/arm64` 플랫폼 타겟의 Docker 이미지를 빌드합니다.
  2. **Push:** 빌드된 이미지를 고유한 태그(예: Git Commit SHA)와 함께 보안이 적용된 GitLab Private Container Registry에 안전하게 업로드합니다.
  3. **Update Manifest:** 새로운 이미지 태그가 생성되면, 배포용 Helm Chart의 `values.yaml` 파일 내 이미지 버전 값을 스크립트로 자동 업데이트하고 Git 저장소에 반영(Commit)합니다.

---

## 3. Continuous Deployment (CD): ArgoCD 기반 GitOps
기존의 CI/CD 파이프라인은 CI 서버가 K8s 클러스터에 직접 접근하여 명령을 내리는 'Push 방식'을 주로 사용했습니다. 하지만 이는 클러스터의 인증 정보(Kubeconfig)가 외부 CI 서버에 노출되는 **보안 취약점**을 가집니다.

이를 해결하기 위해 K8s 내부에서 동작하며 Git 저장소의 상태를 감시하고 끌어오는 **'Pull 방식'의 GitOps 에이전트, ArgoCD**를 도입했습니다.

### 🔄 핵심 작동 원리 (The GitOps Way)
* **Single Source of Truth (단일 진실 공급원):** K8s 클러스터가 어떤 상태여야 하는지(Desired State)에 대한 모든 정의는 오직 Git 저장소의 Helm Chart에만 기록됩니다.
* **상태 동기화 (Sync):** ArgoCD는 3분 주기로 Git 저장소를 폴링(Polling)합니다. CI 파이프라인에 의해 `values.yaml`의 이미지 태그가 변경되면, ArgoCD는 현재 클러스터의 상태(Live State)와 Git의 상태(Desired State)가 불일치(OutOfSync)함을 감지합니다.
* **자동 롤링 업데이트 (Automated Rolling Update):** 불일치가 감지되면 ArgoCD는 즉시 새로운 버전의 파드를 띄우고 기존 파드를 종료하는 무중단 배포를 자동으로 수행하여 두 상태를 일치(Synced)시킵니다.
* **자가 치유 (Self-Healing):** 누군가 실수로 (또는 악의적으로) 클러스터 내부에서 `kubectl delete pod` 등의 명령으로 인프라를 훼손하더라도, ArgoCD가 이를 감지하고 즉각 Git에 정의된 정상 상태로 복구시킵니다.