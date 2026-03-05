# 🗂️ Kube-Fortune 프로젝트 구성요소 완전 정리

---

## 1. 전체 흐름 한눈에 보기

```
개발자 (로컬 Mac)
    │
    │  git push
    ▼
GitLab (코드 저장소)
    │
    │  코드 변경 감지 → CI 파이프라인 자동 실행
    ▼
GitLab CI (.gitlab-ci.yml)
    │
    │  ① Docker 이미지 빌드
    │  ② GitLab Registry에 이미지 push
    │  ③ k8s/*/deployment.yaml의 이미지 태그 자동 업데이트 후 commit
    ▼
GitLab Registry (이미지 저장소)
    │
ArgoCD (GitOps 컨트롤러)
    │
    │  Git 변경사항 감지 → K8s 클러스터에 자동 배포
    ▼
K8s 클러스터 (마스터 1 + 워커 2)
    │
    ├── fortune-frontend (Vue.js, replicas: 2)
    ├── fortune-backend  (Flask, replicas: 2~5, HPA 적용)
    └── mysql            (StatefulSet, PVC 1Gi)
```

---

## 2. 구성요소별 상세 역할

### 🖥️ 인프라 레이어

| 구성요소 | 역할 | 왜 이렇게 설정했나 | 효과 |
| :--- | :--- | :--- | :--- |
| **Mac UTM VM** (3대) | K8s 노드로 동작하는 가상머신 | 실제 서버 없이 온프레미스 K8s 환경을 로컬에서 재현 | 클라우드 비용 없이 실제 운영 환경과 동일한 구조 학습 가능 |
| **k8s-master** (192.168.64.10) | K8s 컨트롤 플레인. API 서버, 스케줄러, etcd 실행 | 마스터/워커 분리는 실제 K8s 아키텍처 그대로 구현 | 파드 배치 결정, 클러스터 상태 관리 |
| **k8s-worker1** (192.168.64.11) | 실제 파드가 실행되는 워커 노드 | 워커 2개로 HA(고가용성) 환경 구현 | 파드가 두 노드에 분산 배치되어 한 노드 장애 시에도 서비스 유지 |
| **k8s-worker2** (192.168.64.12) | 실제 파드가 실행되는 워커 노드 | 위와 동일 | 위와 동일 |
| **Flannel CNI** | 파드 간 네트워크 통신 담당 | K8s는 CNI 플러그인 없이 파드 간 통신 불가 | 서로 다른 노드의 파드끼리 IP로 통신 가능하게 함 |

---

### 📦 코드 & 이미지 관리 레이어

| 구성요소 | 역할 | 왜 이렇게 설정했나 | 효과 |
| :--- | :--- | :--- | :--- |
| **GitLab** (192.168.64.20) | 코드 저장소 + CI/CD 플랫폼 | GitHub 대신 온프레미스 GitLab으로 전체 파이프라인을 내부망에서 구성 | 외부 인터넷 없이 코드 관리, CI 실행, 이미지 저장 모두 가능 |
| **GitLab Registry** (192.168.64.20:5050) | Docker 이미지 저장소 | 빌드한 이미지를 K8s가 pull할 수 있는 사설 레지스트리 필요 | CI가 빌드한 이미지를 저장하고, K8s가 배포 시 이 이미지를 사용 |
| **imagePullSecret** | K8s가 사설 레지스트리에서 이미지를 pull할 때 사용하는 인증 정보 | GitLab Registry는 인증 없이 접근 불가 | K8s가 `192.168.64.20:5050`에서 이미지를 정상적으로 내려받을 수 있게 함 |

---

### ⚙️ CI/CD 레이어

| 구성요소 | 역할 | 왜 이렇게 설정했나 | 효과 |
| :--- | :--- | :--- | :--- |
| **`.gitlab-ci.yml`** | git push 시 자동으로 실행되는 파이프라인 정의 파일 | 수동 빌드/배포 과정을 자동화 | 코드 수정 후 push만 하면 빌드~배포까지 자동 진행 |
| **CI 빌드 단계** | `docker build`로 backend/frontend 이미지 생성 | 소스코드를 실행 가능한 컨테이너 이미지로 변환 | 어떤 환경에서도 동일하게 실행되는 불변 이미지 생성 |
| **CI push 단계** | 빌드된 이미지를 GitLab Registry에 업로드 | K8s가 이미지를 pull할 수 있도록 중앙 저장소에 보관 | 클러스터의 모든 노드가 동일한 이미지를 사용 가능 |
| **`ci: update image tags to 49996d62 [skip ci]`** | CI 봇이 자동으로 `deployment.yaml`의 이미지 태그를 새 커밋 해시로 업데이트하는 커밋 | ArgoCD는 Git을 Single Source of Truth로 사용하므로, 이미지 태그가 Git에 기록되어야 ArgoCD가 새 버전을 감지하고 배포할 수 있음 | git push 한 번으로 이미지 빌드 → 태그 업데이트 → 자동 배포까지 전체 파이프라인이 완성됨 |
| **`[skip ci]`** | 이 커밋은 CI 파이프라인을 다시 실행하지 말라는 지시어 | 태그 업데이트 커밋이 다시 CI를 트리거하면 무한 루프 발생 | CI 봇 커밋 → CI 재실행 → CI 봇 커밋 → ... 의 무한 루프 방지 |
| **커밋 해시 (49996d62)** | 해당 소스코드 커밋과 1:1 대응하는 이미지 태그 | `latest` 태그는 어떤 버전인지 추적 불가. 커밋 해시를 태그로 쓰면 어떤 코드로 빌드된 이미지인지 정확히 추적 가능 | 배포 문제 발생 시 어떤 커밋의 이미지가 실행 중인지 즉시 파악 가능 |

---

### 🚀 배포 레이어 (GitOps)

| 구성요소 | 역할 | 왜 이렇게 설정했나 | 효과 |
| :--- | :--- | :--- | :--- |
| **ArgoCD** | Git 저장소의 K8s 매니페스트를 감시하다가 변경사항이 생기면 클러스터에 자동 반영하는 GitOps 컨트롤러 | `kubectl apply`로 수동 배포 시 현재 클러스터 상태를 알 수 없고 실수 가능. ArgoCD는 Git = 클러스터 상태를 보장 | CI 봇이 이미지 태그를 Git에 커밋하면 ArgoCD가 감지하여 자동으로 새 파드를 롤링 업데이트로 배포 |
| **`argocd-app.yaml`** | ArgoCD가 어떤 Git 저장소의 어떤 경로를 감시할지 정의하는 파일 | ArgoCD에 "이 Git 경로의 yaml을 이 네임스페이스에 배포하라"고 알려주는 설정 | `k8s/` 하위의 모든 매니페스트가 ArgoCD의 관리 범위에 들어옴 |
| **`exclude: **/secret.yaml`** | ArgoCD가 `secret.yaml`은 배포하지 않도록 제외 설정 | Secret에는 DB 비밀번호 등 민감 정보가 있어 Git에 올리면 안 되고, ArgoCD가 관리하면 안 됨 | Secret은 `kubectl create secret` 명령어로 직접 주입하고, ArgoCD는 건드리지 않음 |
| **Self-Heal** | 클러스터 상태가 Git과 달라지면 자동으로 Git 기준으로 되돌리는 기능 | 누군가 실수로 `kubectl`로 직접 수정해도 ArgoCD가 원래 상태로 복구 | 클러스터 상태가 항상 Git과 일치함을 보장 |
| **Rolling Update** | 파드를 한 번에 교체하지 않고 순서대로 교체하는 배포 방식 | 배포 중 서비스 중단 없이 새 버전으로 전환 | 새 파드가 Running이 된 후 기존 파드가 종료되므로 무중단 배포 |

---

### 🏗️ K8s 리소스 레이어

| 구성요소 | 역할 | 왜 이렇게 설정했나 | 효과 |
| :--- | :--- | :--- | :--- |
| **Deployment** | 파드의 desired state(몇 개를 어떤 이미지로 실행할지)를 선언 | 파드를 직접 관리하지 않고 Deployment가 파드 생명주기를 관리 | 파드가 죽으면 자동 재시작, 롤링 업데이트, 롤백 가능 |
| **Service** | 파드에 고정 IP와 DNS를 부여하고 로드밸런싱하는 리소스 | 파드는 재시작 시 IP가 바뀌므로 고정 진입점 필요 | `fortune-backend-service`로 항상 백엔드에 접근 가능. 파드가 2개면 자동 로드밸런싱 |
| **Ingress** | 도메인/경로 기반으로 외부 트래픽을 내부 Service로 라우팅하는 L7 로드밸런서 | NodePort만으로는 경로 기반 라우팅 불가 | `kube-fortune.local/api/*` → 백엔드, `kube-fortune.local/*` → 프론트엔드로 분기 |
| **HPA** (fortune-backend-hpa) | CPU 사용률이 임계값(60%)을 초과하면 파드 수를 자동으로 늘리는 리소스 | 트래픽 급증 시 수동으로 replicas를 늘리는 것은 대응이 늦음 | 부하 증가 감지 → 파드 2개 → 4개 자동 확장, 부하 감소 시 다시 축소 |
| **StatefulSet** (mysql) | 파드에 고정 이름과 PVC를 부여하는 리소스. Deployment와 달리 순서와 이름이 고정됨 | MySQL은 데이터 영속성이 필요하고, 재시작 시 같은 스토리지에 연결되어야 함 | MySQL 파드가 재시작돼도 항상 같은 PVC에 연결되어 데이터 유지 |
| **PVC** (mysql-pvc) | 파드가 사용할 스토리지를 요청하는 리소스 | 컨테이너는 재시작 시 데이터가 사라지므로 외부 스토리지 필요 | MySQL 데이터가 파드 외부 볼륨에 저장되어 파드 재시작 후에도 유지 |
| **Secret** (mysql-secret) | DB 비밀번호 등 민감 정보를 저장하는 리소스 | 비밀번호를 yaml에 평문으로 넣으면 Git에 노출됨 | `kubectl create secret`으로 직접 주입하고, 파드는 환경변수로 참조 |
| **Namespace** (kube-fortune) | K8s 리소스를 논리적으로 격리하는 공간 | argocd, kube-system 등 다른 리소스와 섞이지 않도록 분리 | `kubectl get pods -n kube-fortune`으로 프로젝트 리소스만 조회 가능 |

---

### 🔧 IaC 레이어

| 구성요소 | 역할 | 왜 이렇게 설정했나 | 효과 |
| :--- | :--- | :--- | :--- |
| **Ansible** | VM에 설정을 자동으로 적용하는 IaC 도구 | VM 재부팅 후 CNI 데드락 등 장애가 반복되어 수동 복구가 비효율적 | `ansible-playbook` 한 번 실행으로 3개 노드 모두 동일하게 설정 적용 |
| **`k8s-node-recovery.yml`** | swap 비활성화, CNI cleanup 서비스 등록, CoreDNS 재시작을 자동화하는 Ansible Playbook | VM 재부팅 시 발생하는 CNI 데드락을 부팅 시점에 자동 해결 | 재부팅 후 수동 개입 없이 클러스터가 정상 복구됨 |
| **`cni-cleanup.service`** | 부팅 시 CNI 네트워크 설정을 초기화하는 systemd 서비스 | Flannel과 kubelet 간 순환 의존(데드락) 방지 | VM 재부팅 후 파드 간 네트워크가 자동으로 정상화됨 |

---

### 🧪 테스트 레이어

| 구성요소 | 역할 | 왜 이렇게 설정했나 | 효과 |
| :--- | :--- | :--- | :--- |
| **k6** | JavaScript 기반 부하 테스트 도구 | Virtual Users(VU) 개념으로 정확한 동시 접속자 수 제어 가능. TPS/응답시간/에러율 자동 리포트 | 실제 서비스 트래픽 급증 상황을 시뮬레이션하여 시스템 한계 파악 |
| **`tests/load-test.js`** | k6 부하 테스트 스크립트 | 테스트 조건(VU 수, 지속시간, 엔드포인트)을 코드로 관리 | `k6 run load-test.js` 한 줄로 재현 가능한 테스트 실행 |
| **`watch -n 2 kubectl top pods`** | 2초마다 파드의 CPU/메모리 사용량을 갱신하여 출력 | 부하 테스트 중 실시간으로 CPU 변화를 관찰하기 위해 | 무드등 UI 상태 변화와 실제 CPU 수치를 동시에 확인 가능 |
| **Metrics Server** | 파드의 CPU/메모리 사용량을 수집하는 K8s 컴포넌트 | HPA가 스케일 아웃 결정을 내리려면 CPU 메트릭이 필요 | `kubectl top pods` 명령어 사용 가능, HPA 자동 스케일 아웃의 기반 데이터 제공 |

---

### 🌟 애플리케이션 레이어

| 구성요소 | 역할 | 왜 이렇게 설정했나 | 효과 |
| :--- | :--- | :--- | :--- |
| **fortune-frontend** (Vue.js) | 사용자가 접속하는 웹 UI. 사주 입력 폼, 결과 화면, 무드등 UI 제공 | 프론트엔드/백엔드 분리로 각각 독립 배포 가능 | 프론트엔드만 수정해도 백엔드 재배포 불필요 |
| **인프라 무드등 (Mood Lamp)** | 백엔드 파드의 CPU 사용량을 `/api/status`로 조회하여 idle/normal/hot 상태를 색상으로 표시하는 UI | K8s Metrics Server의 데이터를 시각화하여 인프라 상태를 직관적으로 표현 | 부하 테스트 중 CPU 급증을 브라우저에서 실시간으로 확인 가능 |
| **fortune-backend** (Flask) | 사주풀이 API 처리, DB CRUD, Gemini API 호출, Metrics Server 조회 담당 | Python Flask로 빠르게 REST API 구현 | `/api/fortune`, `/api/login`, `/api/status` 등 모든 비즈니스 로직 처리 |
| **DBUtils PooledDB** | Flask가 MySQL 커넥션을 미리 생성해두고 재사용하는 커넥션 풀 | 매 요청마다 새 커넥션을 생성하면 동시 요청 증가 시 커넥션 경합 발생 | 500 VU 부하 테스트에서 p90 응답시간 802ms → 403ms로 50% 개선 |
| **Gemini API** (`google-genai`) | Google의 LLM API. 사주 정보를 받아 AI 풀이 텍스트를 생성 | 직접 LLM을 구축하지 않고 API로 AI 기능을 애플리케이션에 통합 | 사용자가 입력한 생년월일/이름으로 개인화된 사주풀이 텍스트 생성 |
| **MySQL** | 사용자 정보와 사주풀이 결과를 저장하는 관계형 DB | 사용자 로그인, 사주 기록 조회 등 영속적 데이터 저장 필요 | 로그인한 사용자의 과거 사주 기록 조회 가능 |
