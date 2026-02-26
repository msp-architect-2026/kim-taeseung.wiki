# 🛠️ Tech Stack & Decisions (기술 스택 및 선정 배경)

본 프로젝트는 단순한 기능 구현을 넘어, 제한된 온프레미스(ARM64 가상화) 환경에서 **클라우드 네이티브(Cloud Native) 아키텍처**를 완벽하게 모사하기 위해 각 기술의 장단점(Trade-offs)을 엄밀히 비교하고 선정했습니다.

## Tech Stack

### ⚛️ Frontend
<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"> <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white"> <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white">

### 🐍 Backend & AI
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"> <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white"> <img src="https://img.shields.io/badge/Gunicorn-499848?style=for-the-badge&logo=gunicorn&logoColor=white"> <img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=google&logoColor=white">

### 💾 Database
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white">

### ☸️ Infrastructure & DevOps
<img src="https://img.shields.io/badge/Ubuntu_22.04-E95420?style=for-the-badge&logo=ubuntu&logoColor=white"> <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white"> <img src="https://img.shields.io/badge/GitLab-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white"> <img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white"> <img src="https://img.shields.io/badge/Helm-0F1689?style=for-the-badge&logo=helm&logoColor=white"> <img src="https://img.shields.io/badge/NGINX-009639?style=for-the-badge&logo=nginx&logoColor=white">

<br>

---

## 1. 인프라 및 컨테이너 오케스트레이션 (Infrastructure)
### 🖥️ UTM 가상화 및 Ubuntu 22.04 LTS
* **도입 배경:** 클라우드 인스턴스(EC2 등)를 대여하지 않고 로컬 PC 자원만으로 온프레미스(On-Premise) 환경을 모사하기 위해 `UTM` 가상화 소프트웨어를 도입했습니다.
* **OS 선정:** 클러스터 노드용 운영체제로는 엔터프라이즈 환경에서 가장 널리 쓰이며 K8s 컴포넌트들과의 호환성이 가장 뛰어난 `Ubuntu 22.04 LTS(Long Term Support)` 버전을 채택하여, 장기적으로 안정적인 운영 기반을 다졌습니다.
### ☸️ Kubernetes (kubeadm)
* **도입 배경:** EKS, GKE 같은 클라우드 관리형(Managed) 서비스를 사용하면 클릭 몇 번으로 클러스터 구축이 가능합니다. 하지만 쿠버네티스의 두뇌 역할을 하는 제어 평면(Control Plane)의 내부 동작 원리를 깊이 이해하고 트러블슈팅 역량을 증명하기 위해, 가상 머신(VM) 위에 `kubeadm` 도구를 사용하여 클러스터를 바닥부터 직접 프로비저닝(From-Scratch)했습니다.
* **아키텍처 대응 (ARM64 생태계 극복):** 
  * **환경적 제약:** 전통적인 서버 인프라는 대부분 Intel/AMD(x86_64) 기반입니다. 하지만 본 프로젝트는 ARM64 아키텍처 기반의 환경에서 구축되었습니다. x86_64용으로 만들어진 기존의 수많은 도커 이미지들을 ARM64 환경에서 실행하면 `exec format error`(아키텍처 불일치 오류)가 발생하며 컨테이너가 구동되지 않습니다.
  * **해결 및 입증:** 이를 극복하기 위해 단순히 남의 코드를 복사하는 것에 그치지 않고, 프론트엔드와 백엔드 도커 이미지를 빌드할 때 명시적으로 `linux/arm64` 플랫폼을 타겟팅하여 자체 빌드했습니다. 또한, Metrics Server나 Ingress Controller 같은 K8s 필수 컴포넌트들도 ARM64 호환 버전을 찾아 매니페스트를 수정 및 배포함으로써, 최근 AWS Graviton 등 클라우드 업계에서 각광받는 'ARM 기반 고효율 서버 생태계'에 완벽히 적응하고 다룰 수 있는 역량을 입증했습니다.



### 🐳 Containerd (CRI)
* **도입 배경 (Docker 심 제거와 오버헤드 감소):** 
  * **과거의 문제점:** 쿠버네티스는 원래 컨테이너를 실행하기 위해 'Docker Engine'을 사용했습니다. 하지만 쿠버네티스의 통신 표준(CRI)을 Docker가 지원하지 않았기 때문에, 둘 사이를 통역해 주는 `dockershim(도커 심)`이라는 무거운 중간 다리가 필요했습니다.
  * **개선점:** K8s v1.24부터 이 비효율적인 `dockershim` 지원이 완전히 중단되었습니다. 이에 따라 본 프로젝트는 무거운 Docker Engine을 거치지 않고, 쿠버네티스가 표준 인터페이스(CRI)를 통해 컨테이너 핵심 실행기인 `containerd`와 직접 통신하도록 아키텍처를 재설계했습니다.
  * **도입 효과:** 통역 과정(중간 다리)이 사라지면서 통신 단계가 단축되었습니다. 그 결과 파드(Pod)의 생성 및 시작 속도가 현저히 빨라졌고, 노드(VM)가 차지하는 CPU와 메모리 리소스 낭비(오버헤드)가 크게 줄어들어 한정된 온프레미스 자원을 극도로 효율적으로 사용할 수 있게 되었습니다.

### 📊 Metrics Server
* **도입 배경:** HPA(Horizontal Pod Autoscaler)의 동작과 프론트엔드의 '인프라 무드등(CPU 시각화)' 기능을 구현하기 위한 필수 컴포넌트입니다.
* **대안 비교 (Prometheus vs Metrics Server):** Prometheus와 Grafana를 도입하면 훨씬 정밀한 모니터링이 가능하지만, 현재 아키텍처에서는 오버엔지니어링(Over-engineering) 요소가 될 수 있어, K8s 코어 메트릭만 가볍게 수집하는 `Metrics Server`를 채택했습니다.
## 2. CI/CD 및 배포 자동화 (GitOps)

### 🦊 GitLab CE (Community Edition)
* **도입 배경 (vs Docker Compose):** 많은 토이 프로젝트가 리소스 절약을 위해 GitLab을 K8s 워커 노드에 Docker Compose로 가볍게 띄웁니다. 하지만 엔터프라이즈 환경에서는 **코드 저장소(VCS/CI)와 서비스 실행 환경(Target Cluster)의 물리적/논리적 격리**가 필수입니다. 따라서 독립된 VM에 GitLab CE를 Native 수준으로 프로비저닝하여, CI 서버가 K8s 클러스터의 I/O 자원을 간섭하지 않도록 아키텍처를 분리했습니다.

### 🏃‍♂️ GitLab Runner (Docker Executor)
* **도입 배경:** 퍼블릭망의 GitHub Actions 대신 온프레미스 폐쇄망 내부에 자체 빌드 환경을 구축했습니다. Runner를 `Privileged` 모드로 설정하여 컨테이너 내부에서 도커 이미지를 굽는 DinD(Docker-in-Docker) 환경을 구성했으며, ARM64 호환 이미지를 성공적으로 빌드해 냅니다.

### 🐙 ArgoCD & Helm
* **도입 배경 (Pull vs Push):** CI 서버가 K8s 클러스터에 직접 접근(Push)하면 Kubeconfig 인증 정보가 CI 서버에 노출되는 보안 취약점이 발생합니다. 이를 방지하기 위해 클러스터 내부에서 Git 저장소를 감시하고 끌어오는 'Pull 방식'의 에이전트 `ArgoCD`를 도입해 완벽한 선언적 GitOps를 완성했습니다.
* **Helm 도입:** 원시 YAML 파일을 사용하지 않고 `Helm`을 패키지 매니저로 도입하여, CI 파이프라인이 `values.yaml`의 이미지 태그만 동적으로 업데이트할 수 있도록 배포 유연성을 확보했습니다.
## 3. 네트워크 및 보안 (Network & Security)

### 🚦 Ingress-Nginx Controller
* **도입 배경:** 마이크로서비스(Frontend, Backend)들을 각각 NodePort나 LoadBalancer로 외부에 노출하면 보안 포인트가 늘어나고 포트 관리가 복잡해집니다. 이를 해결하기 위해 `Ingress-Nginx`를 클러스터의 단일 진입점(Single Point of Entry)으로 구축하고, L7 애플리케이션 계층에서 경로(`/` 및 `/api`) 기반으로 트래픽을 안전하게 라우팅했습니다.

### 🔐 K8s Secret & ConfigMap
* **도입 배경:** 12-Factor App 방법론에 따라 '설정과 코드의 분리'를 철저히 지켰습니다. Gemini API Key와 같은 민감 정보는 암호화된 `Secret`으로, 환경 변수는 `ConfigMap`으로 파드에 주입하여 도커 이미지의 재빌드 없이 인프라 설정을 제어할 수 있게 구성했습니다.
## 4. 애플리케이션 아키텍처 (Application MSA)

### ⚛️ Frontend: React.js + Vite + Tailwind CSS
* **Vite 도입 배경 (vs Webpack/CRA):** 전통적인 Create React App(Webpack 기반)은 모듈이 많아질수록 빌드 속도가 현저히 느려집니다. 빠른 CI/CD 파이프라인(도커 이미지 빌드)을 위해, 최신 브라우저의 네이티브 ESM을 활용하여 콜드 스타트와 빌드 속도를 극단적으로 끌어올린 차세대 빌드 툴 `Vite`를 채택했습니다.
* **Tailwind CSS 도입 배경:** 별도의 CSS 파일을 오가며 클래스명을 짓는 데 에너지를 쏟기보다, HTML 태그 내부에 유틸리티 클래스를 직관적으로 조립하는 `Tailwind CSS`를 도입했습니다. 이를 통해 컴포넌트의 모듈화를 가속화하고, 런타임 오버헤드가 없는 가벼운 반응형 웹 UI를 신속하게 구축했습니다.

### 🐍 Backend: Python Flask + Gunicorn (WSGI)
* **Python Flask 도입 배경:** 사주풀이 로직을 처리하기 위해 Google Gemini API와 연동해야 했습니다. AI 및 데이터 생태계 지원이 가장 압도적인 언어가 Python이며, 그중에서도 무거운 Spring Boot나 Django 대신 마이크로서비스(API 중계) 구축에 최적화된 경량 웹 프레임워크인 `Flask`를 채택해 컨테이너의 무게를 줄였습니다.
* **Gunicorn 도입 배경:** Flask에 내장된 기본 개발용 서버는 한 번에 하나의 요청만 처리할 수 있어 실제 K8s 운영 환경(Production)에는 적합하지 않습니다. 따라서 클라이언트의 수많은 동시 접속 요청을 여러 개의 워커(Worker) 프로세스로 분산시켜 안정적으로 처리해 주는 Python WSGI HTTP 서버인 `Gunicorn`을 결합하여 백엔드의 동시성 처리 능력을 확보했습니다.

### 💾 Database: MySQL & K8s Persistent Volume (상태 관리 전략의 진화)
* **초기 PoC 설계 (Stateless):** 프로젝트 초기에는 K8s 인프라(오토스케일링, L7 라우팅) 검증에 집중하기 위해 DB 없이 브라우저의 `localStorage`를 활용한 무상태(Stateless) 아키텍처를 채택했습니다.
* **아키텍처 진화 (Stateful 전환):** 인프라 코어 검증 완료 후, 엔터프라이즈 환경에서 필수적인 '데이터 영속성(Persistence)'을 증명하기 위해 클러스터 내부에 **MySQL**을 배포했습니다. 
* **K8s Storage (PV/PVC) 활용:** 데이터베이스 컨테이너가 죽거나 재시작될 때 데이터가 날아가는 휘발성 문제를 해결하기 위해, K8s의 `Persistent Volume (PV)`과 `Persistent Volume Claim (PVC)` 리소스를 생성하고 마운트하여 진정한 의미의 **Stateful 아키텍처**를 완성했습니다.

## 5. 외부 서비스 연동 (External Service)

### 🧠 Google Gemini API (2.5 Flash)
* **도입 배경 (vs OpenAI ChatGPT):** 사주풀이 로직을 처리하기 위해 LLM(대규모 언어 모델)이 필요했습니다. OpenAI의 GPT 모델이 대중적이지만 API 사용 비용이 발생합니다. 본 포트폴리오 프로젝트의 영속적인 운영과 비용 최적화(Cost Optimization)를 위해, 텍스트 처리 속도가 매우 빠르면서도 넉넉한 무료 할당량을 제공하는 `Google Gemini 2.5 Flash` 모델을 채택하여 유지보수 비용을 완벽히 통제했습니다.
### 🗣️ 고도화된 프롬프트 엔지니어링 (Prompt Engineering)
* **도입 배경:** 단순한 텍스트 출력을 넘어, 프론트엔드 컴포넌트가 인식하고 파싱(Parsing)할 수 있는 규격화된 장문 데이터를 얻기 위해 프롬프트 구조를 고도화했습니다.
* **기술적 구현:** 
  1. **페르소나 부여:** '20년 차 베테랑 개발자이자 명리학 전문가'라는 구체적인 역할을 부여해 출력물의 톤앤매너(유머와 전문성)를 제어했습니다.
  2. **지시와 템플릿의 격리:** AI가 지시문을 그대로 출력하는 프롬프트 누수(Leakage)를 막기 위해, `[지시사항]`과 `[출력 형식]`을 엄격히 분리하여 8192 토큰 한도 내에서 낭비 없이 완벽한 마크다운(Markdown) 텍스트를 생성하도록 통제했습니다.