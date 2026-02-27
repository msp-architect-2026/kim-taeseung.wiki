# 🔥 Troubleshooting (문제 해결 및 회고)

본 문서에서는 Kube-Fortune 프로젝트를 구축하고 고도화하는 과정에서 발생한 주요 기술적 이슈들과, 이를 아키텍처 관점에서 어떻게 해결했는지 기록합니다.

---

## 🚨 Issue 1. AI 응답 잘림(Truncation) 및 UI 렌더링 실패 현상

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

## 🚨 Issue 2. 온프레미스 DinD 환경의 BuildKit 레지스트리 인증 및 HTTPS 통신 거부 장애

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

## 🚨 Issue 3. GitOps 매니페스트 동기화(sed) 누락 및 443 포트 차단 장애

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