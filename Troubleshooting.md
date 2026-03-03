# 🔥 Troubleshooting (문제 해결 및 회고)

본 문서에서는 Kube-Fortune 프로젝트를 구축하고 고도화하는 과정에서 발생한 주요 기술적 이슈들과, 이를 아키텍처 관점에서 어떻게 해결했는지 기록합니다.

---

## Issue 1. AI 응답 잘림(Truncation) 및 UI 렌더링 실패 현상

### 🛑 증상 (Symptom)
* 사주풀이 결과를 요청했을 때, 응답 텍스트가 중간(PART 1의 배포운)에서 뚝 끊기는 현상이 발생했습니다.
* 백엔드에서 텍스트가 훼손된 채로 전달되자, 프론트엔드가 이를 파싱(가위질)하지 못해 야심 차게 기획했던 '2026년 올해 총운 보기(해금 버튼)' UI가 아예 화면에 렌더링되지 않는 연쇄 장애가 발생했습니다.

### 🕵️‍♂️ 원인 분석 (Root Cause)
이 문제는 백엔드의 AI 프롬프트 로직과 모델의 설정값 한계가 복합적으로 얽혀 발생했습니다.
1. **AI 토큰 한계 (Token Limit):** Gemini API 호출 시 `max_output_tokens`가 기본값(4096)으로 설정되어 있었습니다. 한글은 영어보다 토큰 소모량이 많아, 프리미엄 수준의 장문 사주를 한 번에 생성하기에는 4096 토큰이 턱없이 부족하여 중간에 강제 종료(Truncation)된 것입니다.
2. **프롬프트 누수 (Prompt Leakage):** 프롬프트 내부에 [지시사항]과 [출력 템플릿]이 명확히 분리되지 않아, AI가 "이곳에 재미있게 길게 써주세요"라는 지시문 자체를 출력 결과물로 착각하여 그대로 내뱉으며 소중한 토큰을 낭비했습니다.

### 🛠️ 해결책 (Resolution)
1. **토큰 한도 상향:** `app.py`의 `GenerationConfig` 설정에서 `max_output_tokens`를 8192로 대폭 상향하여, AI가 장문의 글을 끝까지 생성할 수 있는 넉넉한 버퍼를 제공했습니다.
2. **프롬프트 구조의 엄격한 분리:** 프롬프트를 `[의뢰인 정보]`, `[지시사항]`, `[출력 형식]` 세 가지 구역으로 완벽하게 격리했습니다. AI가 지시문은 속으로만 이해하고, 겉으로는 정해진 마크다운 템플릿 뼈대에 맞춰 텍스트만 채워 넣도록 '시스템 프롬프트'를 고도화하여 누수 현상을 원천 차단했습니다.

### 💡 아키텍트의 시선 (Trade-off & Next Step)
현재는 클라이언트의 대기 시간을 줄이기 위해 한 번의 API 호출로 PART 1, 2, 3의 텍스트를 모두 생성하여 가져오는 방식을 채택했습니다. 
하지만 향후 서비스 트래픽이 급증하여 Google API의 분당 토큰 제한(TPM, Tokens Per Minute)에 도달하게 된다면, **'올해 총운 보기' 버튼을 누르는 순간에만 PART 3 데이터를 별도로 요청하는 '지연 로딩(Lazy Loading) API 아키텍처'로 전환**하여 서버와 API의 부하를 분산시킬 계획입니다.

---

## Issue 2. 온프레미스 DinD 환경의 BuildKit 레지스트리 인증 및 HTTPS 통신 거부 장애

### 🛑 증상 (Symptom)
GitLab CI/CD 파이프라인의 `build-and-push` 단계에서 두 가지 치명적인 에러가 연속으로 발생했습니다.
1. `docker login` 시도 시 `unauthorized: incorrect username or password` 에러가 발생하며 접근이 거부됨.
2. 로그인을 통과한 후 이미지를 푸시할 때, `http: server gave HTTP response to HTTPS client` 에러가 발생하며 통신이 강제 차단됨.

### 🕵️‍♂️ 원인 분석 (Root Cause)
이 문제는 폐쇄망(온프레미스) 환경의 보안 정책과 컨테이너 격리 기술(DinD)의 특징이 충돌하여 발생했습니다.
* **Registry 비활성화 및 변수 누락:** GitLab CE의 Container Registry가 비활성화되어 있어 CI 파이프라인에 `$CI_REGISTRY` 환경 변수가 주입되지 않았습니다. 이로 인해 Docker가 기본값인 Docker Hub로 잘못된 로그인을 시도했습니다.
* **BuildKit의 독립성 (설정 미상속):** 크로스 아키텍처(ARM64) 빌드를 위해 도입한 `docker buildx(BuildKit)` 데몬은 호스트 Docker 데몬의 `insecure-registry` 설정을 상속받지 않는 독립적인 컨테이너로 동작합니다. 따라서 호스트에서 HTTP 통신을 허용했음에도, BuildKit은 자체 보안 정책에 따라 HTTPS(TLS) 통신을 시도하다 응답을 거부당했습니다.

### 🛠️ 해결책 (Resolution)
* **자체 레지스트리 활성화 및 호스트 예외 처리:** `gitlab.rb`를 수정하여 내장 Registry를 활성화하고, GitLab Runner 서버의 `daemon.json`과 파이프라인 `services` 설정에 `--insecure-registry` 옵션을 추가하여 HTTP 경로를 확보했습니다.
* **BuildKit 동적 설정 주입 (buildkitd.toml):** 파이프라인 실행 시 `before_script` 단계에서 BuildKit 전용 설정 파일(`buildkitd.toml`)을 동적으로 생성하여 HTTP 통신을 강제 허용(`http = true`, `insecure = true`)했습니다. 이후 `docker buildx create --config` 명령어로 빌더를 재생성하여 설정을 완벽히 적용했습니다.

### 💡 아키텍트의 시선 (Trade-off & Next Step)
현재는 운영 복잡도를 낮추기 위해 HTTP 기반의 Insecure Registry 우회 방식을 채택했습니다. 하지만 향후 하이브리드 인프라로 확장될 경우 구간 암호화는 필수적입니다. 차기 페이즈에서는 `cert-manager`와 `Let's Encrypt`를 도입하여 전 구간에 내부 TLS 인증서를 자동 프로비저닝하는 아키텍처로 개선할 계획입니다.

---

## Issue 3. GitOps 매니페스트 동기화(sed) 누락 및 443 포트 차단 장애

### 🛑 증상 (Symptom)
CI 파이프라인의 `update-manifest` 잡(Job)이 정상적으로 실행되어 **성공(✅ Passed)** 마크를 띄웠으나, 실제 저장소의 `deployment.yaml` 파일에는 아무런 변경 사항이 반영되지 않았고 자동 커밋도 생성되지 않았습니다.
* 파이프라인 로그: `ℹ️ No manifest changes. Skipping commit.` 메시지 출력.
* 전 단계 에러: `git fetch` 시 443 포트 연결 실패 에러 발생.

### 🕵️‍♂️ 원인 분석 (Root Cause)
* **포트 불일치 (443 vs 80):** CI 스크립트에서 Git 원격 주소를 `https://`로 세팅했으나, 온프레미스 GitLab 서버는 방화벽 내에서 HTTP(80포트)로만 서비스되고 있어 연결이 즉시 차단되었습니다.
* **패턴 매칭 실패 (선언적 상태 불일치):** `sed` 명령어는 `image: 192.168.64.20:5050/...` 형태의 구체적 경로를 찾아 교체하도록 설계되었으나, 실제 `deployment.yaml` 파일에는 설정해둔 임시 경로가 적혀 있었습니다. 패턴 불일치로 인해 `sed`가 작업을 수행하지 않았고, 변경점이 없어 커밋이 스킵되었습니다.

### 🛠️ 해결책 (Resolution)
* **통신 프로토콜 정규화:** `git remote set-url`의 프로토콜을 온프레미스 환경에 맞게 `http://`로 수정하여 통신 장애를 해결했습니다.
* **매니페스트 초기 상태(State) 동기화:** `deployment.yaml`의 초기 `image` 필드 값을 CI 스크립트가 인식할 수 있는 실제 레지스트리 경로 포맷과 100% 동일하게 사전 세팅하여 패턴 매칭을 정상화했습니다. 또한, YAML 내 쉘 명령어 작성 시 표준 블록 지시자(`|`)를 사용하여 스크립트 안정성을 높였습니다.

### 💡 아키텍트의 시선 (Trade-off & Next Step)
이번 장애를 통해 `sed`를 활용한 텍스트 치환 방식의 취약성을 확인했습니다. 관리 포인트 증가 문제를 해결하기 위해, 향후에는 **Kustomize** 또는 **Helm**과 같은 K8s 네이티브 템플릿 엔진을 도입할 예정입니다. `kustomize edit set image` 명령어를 사용하여 보다 구조적이고 선언적인 GitOps 환경으로 이행할 것입니다.

---

## Issue 4. GitOps 선언적 배포 원칙과 Secret 보안 관리의 충돌 해결

### 🛑 증상 (Symptom)
* **사전 예방된 이슈:** ArgoCD가 매니페스트를 자동 배포하도록 `argocd-app.yaml`을 구성할 때, `recurse: true` 옵션으로 인해 Git에 있는 템플릿 형태의 `secret.yaml`까지 배포될 위험 감지.
* **예상 결과:** 관리자가 CLI로 주입한 실제 Gemini API Key가 Git의 빈 값(`BASE64_ENCODED_KEY_HERE`)으로 덮어씌워져 앱 마비 및 네임스페이스 미생성으로 인한 동기화 실패(Sync Fail) 예상.

### 🕵️‍♂️ 원인 분석 (Root Cause)
* **GitOps 철학과의 마찰:** "Git이 유일한 진실의 원천(SSOT)"이라는 원칙과 "민감 키는 Git에 올리지 않는다"는 보안 원칙의 충돌.
* **ArgoCD 동작 특성:** 수동 주입한 Secret을 'Out of Sync'로 간주하여 Git의 빈 상태로 복제(Overwrite)하려 함.

### 🛠️ 해결책 (Resolution)
* **명시적 예외 처리 (Exclude):** `argocd-app.yaml`의 `spec.source.directory` 하위에 `exclude: | secret.yaml` 옵션을 추가하여 Secret 리소스를 배포 대상에서 완전히 격리.
* **동기화 옵션 튜닝:** `syncOptions`에 `CreateNamespace=true` 및 `ApplyOutOfSyncOnly=true`를 선언하여 배포 유연성 확보.

### 💡 아키텍트의 시선 (Trade-off & Next Step)
현재는 `exclude`를 통해 보안을 지켰으나, Secret이 형상 관리에서 누락되는 "절반의 GitOps" 상태입니다. 향후 **SealedSecrets(Bitnami)** 또는 **External Secrets Operator**를 도입하여, 암호화된 매니페스트를 Git에 안전하게 커밋하고 K8s 내부에서 복호화하는 '완전한 GitOps 보안 체계'로 고도화할 계획입니다.

---

## Issue 5. CNI(Flannel) 부팅 레이스 컨디션에 의한 ArgoCD 연결 장애

### 🛑 증상 (Symptom)
* `argocd repo add` 실행 시 `connection refused` 에러 발생.
* `argocd-repo-server` 파드가 `Init:CrashLoopBackOff` 상태로 정지되어 저장소 연결 불가.

### 🕵️‍♂️ 원인 분석 (Root Cause)
* **네트워크 플러그인(CNI)과의 타이밍 이슈:** VM 재부팅 시 Flannel이 서브넷 설정 파일(`/run/flannel/subnet.env`)을 생성하기 전, ArgoCD 파드가 네트워크 할당을 요청함.
* **레이스 컨디션(Race Condition):** 네트워크 준비 미비로 인해 파드 초기화가 실패하고 무한 재시작 루프에 빠짐.

### 🛠️ 해결책 (Resolution)
* **상태 확인 및 강제 재시작:** Flannel 로그에서 `Wrote subnet file...` 메시지를 확인(네트워크 복구 완료)한 뒤, 실패 루프에 갇린 `argocd-repo-server` 및 `applicationset-controller` 파드를 `kubectl delete pod`로 삭제.
* **정상화 유도:** 레플리카셋(ReplicaSet)이 정상 네트워크 위에서 파드를 다시 생성하도록 유도하여 해결.

### 💡 아키텍트의 시선 (Trade-off & Next Step)
파드 강제 재시작은 임시방편이며 클러스터 복원력(Resilience)을 저하시킵니다. 향후 **initContainers**를 활용하여 파드 기동 전 쉘 스크립트로 네트워크 설정 파일의 존재 여부를 폴링(Polling) 대기하도록 매니페스트를 방어적으로 설계할 필요가 있습니다.

---

## Issue 6. Containerd 보안 정책 충돌 및 ImagePull 인증 에러 (403 Forbidden)

### 🛑 증상 (Symptom)
* ArgoCD 배포 시작 후 Backend/Frontend 파드 모두 `ImagePullBackOff` 발생.
* 로그 확인 결과 `http: server gave HTTP response to HTTPS client` 및 `403 Forbidden` 에러 연달아 발생.

### 🕵️‍♂️ 원인 분석 (Root Cause)
* **Containerd v2.x의 엄격한 HTTPS 정책:** 워커 노드의 containerd(v2.2.1)가 모든 통신에 HTTPS를 강제함. 기존 `hosts.toml` 설정이 버전 호환성 문제로 무시됨.
* **Private Registry 인증 누락:** GitLab Registry가 비공개 저장소임에도 워커 노드가 익명(Anonymous) 접근을 시도하여 403 에러 발생.

### 🛠️ 해결책 (Resolution)
* **Containerd 설정 직접 제어:** 모든 노드의 `/etc/containerd/config.toml`에 `insecure_skip_verify = true` 속성을 하드코딩하고 데몬 재시작하여 HTTP 접근 강제 허용.
* **K8s imagePullSecret 도입:** GitLab PAT를 활용해 `docker-registry` 타입의 Secret(`gitlab-registry-secret`)을 생성하고, `deployment.yaml`의 `imagePullSecrets`에 명시하여 인증 정보 주입.
* **Git 동기화 복구:** CI 봇의 백그라운드 커밋과 로컬 브랜치 충돌 발생 시, `git fetch` 및 `git reset --hard origin/main`으로 형상을 맞춘 뒤 재배포.

### 💡 아키텍트의 시선 (Trade-off & Next Step)
노드 확장 시 수동 설정이 필요한 현재 방식은 확장성이 떨어집니다. 궁극적으로는 **Let's Encrypt 사설 인증서 체계**를 도입하여 Insecure 설정을 원천 제거하거나, 노드 프로비저닝을 자동화하는 **Ansible 플레이북** 내에 해당 로직을 내재화(Infrastructure as Code)하여 자동화 수준을 높여야 합니다.

---

## 🚨 Issue 7. 노드 재부팅 시 CNI 네트워크 데드락 및 연쇄 통신 장애 (CoreDNS, Metrics Server) 해결 및 IaC 자동화

### 🛑 증상 (Symptom)
* **노드 상태 이상:** 가상 머신(VM) 재부팅 후 워커 노드들이 `NotReady` 상태에 빠지며, ArgoCD를 포함한 모든 파드가 `ContainerCreating` 단계에서 멈춤.
* **DNS 해석 실패:** 네트워크 브릿지 초기화로 노드를 복구한 직후, Backend 파드가 내부 DB 주소(`mysql-service`)를 찾지 못해 `Temporary failure in name resolution` 에러와 함께 `CrashLoopBackOff` 발생.
* **모니터링 마비:** `kubectl top` 명령어 실행 시 `-1m CPU`라는 비정상 수치 출력. Metrics Server 파드가 API Server 연결 실패(`no route to host`)로 기동되지 않는 연쇄 장애 발생.

### 🕵️‍♂️ 원인 분석 (Root Cause)
이 문제는 노드 재부팅 시 발생하는 레이스 컨디션(Race Condition)과 강제 네트워크 갱신에 따른 **사이드 이펙트(Side Effect)**가 복합적으로 작용했습니다.

* **CNI 브릿지 충돌 및 데드락:** 재부팅 시 기존 IP 대역을 점유한 `cni0` 브릿지가 삭제되지 않아 `kubelet`이 Flannel 설정을 무한정 기다리는 교착 상태에 빠짐.
* **서비스 디스커버리(CoreDNS) 마비:** 수동으로 네트워크를 재구축했으나, 기존 CoreDNS 파드들은 이전 네트워크 환경의 잔재로 인해 내부 DNS 해석 요청에 응답하지 못함.
* **라우팅 테이블 미갱신 및 TLS 인증 문제:** `kube-proxy`가 갱신된 네트워크 도로망(`iptables`)을 인지하지 못해 Metrics Server의 통신이 차단됨. 또한 온프레미스 특성상 Metrics Server가 `kubelet`의 사설 인증서를 신뢰하지 못하는 문제 발생.

### 🛠️ 해결책 (Resolution)

* **Ansible Playbook을 통한 자가 치유(Self-healing) 로직 배포:** `k8s-node-recovery.yml` 플레이북을 작성하여, 부팅 시 `containerd` 가동 직전 꼬인 CNI 브릿지와 캐시를 자동 청소하는 `cni-cleanup.service`(Systemd)를 전체 노드에 영구 이식.

* **Flannel wait 데드락 제거:** 기존에 `kubelet`이 Flannel의 `subnet.env` 파일 생성을 무한 대기하도록 설정한 `10-flannel-wait.conf`를 Ansible로 제거. kubelet ↔ Flannel 간 순환 의존(circular dependency)을 차단하고, `cni-cleanup.service`가 더 안전하게 역할을 대체하도록 개선.

* **네트워크 갱신 파이프라인 추가:** Ansible 플레이북의 마지막 단계에 `kubectl rollout restart` 명령어를 추가하여 CNI 초기화 시 CoreDNS와 `kube-proxy`도 자동으로 최신 네트워크 정보를 업데이트하도록 개선.
  * 이 때 `kubectl`을 마스터 노드에 위임(`delegate_to`)하는 Task에 `KUBECONFIG` 환경변수를 명시적으로 주입하지 않으면 `become: no` 전환 시 kubeconfig 경로를 찾지 못하는 문제가 발생하여 아래와 같이 보완:
    ```yaml
    environment:
      KUBECONFIG: /home/ubuntu/.kube/config
    ```

* **Ansible SSH 인증 설정:** `hosts.ini` 작성 시 SSH 키 기반 인증(`ansible_ssh_private_key_file`)과 sudo 비밀번호(`ansible_become_pass`)를 명시적으로 설정해야 Playbook이 정상 실행됨. 미설정 시 각각 `Permission denied (publickey,password)` 및 `Missing sudo password` 오류 발생.
  ```ini
  [k8s_nodes:vars]
  ansible_ssh_common_args='-o StrictHostKeyChecking=no'
  ansible_ssh_private_key_file=~/.ssh/ansible_key
  ansible_become_pass=<sudo_비밀번호>
  ```

* **Metrics Server TLS 검증 우회:** `metrics-server` Deployment 설정(`args`)에 `--kubelet-insecure-tls` 플래그를 추가하여 사설 인증서 검증 단계를 통과하도록 조치.

### 💡 아키텍트의 시선 (Trade-off & Next Step)
수동 복구 방식에서 벗어나 노드 스스로가 부팅 시점에 네트워크 충돌을 인지하고 초기화하는 **Provisioning-time Automation**을 달성했습니다. 다만, TLS 검증 우회는 보안상의 Trade-off가 존재하므로, 향후 고도화 단계에서는 **cert-manager**를 도입하여 Kubelet과 Metrics Server 간의 정식 상호 TLS(mTLS) 통신 체계를 구축할 계획입니다.
