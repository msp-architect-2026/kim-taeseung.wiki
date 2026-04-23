# 🛠️ Tech Stack & Decisions (기술 스택 및 선정 배경)

본 프로젝트는 단순한 기능 구현을 넘어, 제한된 온프레미스(ARM64 가상화) 환경에서 **클라우드 네이티브(Cloud Native) 아키텍처**를 완벽하게 모사하기 위해 각 기술의 장단점(Trade-offs)을 엄밀히 비교하고 선정했습니다. 

솔루션 아키텍트 관점에서 직면했던 문제 상황과 대안 비교, 그리고 이 결정들이 최종적으로 사용자에게 **어떤 실질적인 가치**를 제공했는지 기록합니다.

---

## 🗂️ Tech Stack Overview

### 1. ⚛️ Frontend
<img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"> <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white"> <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white">

### 2. 🐍 Backend & AI
<img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"> <img src="https://img.shields.io/badge/Flask-000000?style=for-the-badge&logo=flask&logoColor=white"> <img src="https://img.shields.io/badge/Gunicorn-499848?style=for-the-badge&logo=gunicorn&logoColor=white"> <img src="https://img.shields.io/badge/Google_Gemini-8E75B2?style=for-the-badge&logo=google&logoColor=white">

### 3. 💾 Database & Optimization
<img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"> <img src="https://img.shields.io/badge/DBUtils-4479A1?style=for-the-badge&logo=python&logoColor=white">

### 4. 🖥️ Infrastructure & Monitoring
<img src="https://img.shields.io/badge/Ubuntu_22.04-E95420?style=for-the-badge&logo=ubuntu&logoColor=white"> <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white"> <img src="https://img.shields.io/badge/MetalLB-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white"> <img src="https://img.shields.io/badge/NGINX-009639?style=for-the-badge&logo=nginx&logoColor=white"> <img src="https://img.shields.io/badge/Ansible-EE0000?style=for-the-badge&logo=ansible&logoColor=white">

### 5. 🚀 CI/CD & Testing
<img src="https://img.shields.io/badge/GitLab-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white"> <img src="https://img.shields.io/badge/ArgoCD-EF7B4D?style=for-the-badge&logo=argo&logoColor=white"> <img src="https://img.shields.io/badge/k6-7D64FF?style=for-the-badge&logo=k6&logoColor=white">

<br>

---

## 1. 프론트엔드 (Frontend)

### ⚛️ React.js + Vite + Tailwind CSS
* **🛑 직면한 문제:** 전통적인 Webpack(CRA) 방식은 모듈이 많아질수록 빌드 속도가 현저히 느려져 CI/CD 파이프라인의 전체 배포 시간을 지연시켰으며, 별도의 CSS 파일 관리는 개발 생산성을 떨어뜨렸습니다.
* **⚖️ 대안 비교:** 
  * 빌드 도구: Webpack(무거움) vs. **Vite(네이티브 ESM 기반, 극강의 속도)**
  * 스타일링: Vanilla CSS(파일 분리) vs. **Tailwind CSS(유틸리티 클래스 직관적 조립)**
* **🎯 의사결정:** 콜드 스타트와 도커 이미지 빌드 속도를 극단적으로 끌어올리기 위해 차세대 빌드 툴인 `Vite`를 채택하고, 런타임 오버헤드가 없는 `Tailwind CSS`를 `React`에 결합했습니다.
* **💎 창출 가치:** **"CI/CD 파이프라인의 프론트엔드 빌드 시간을 획기적으로 단축하여 배포 주기를 앞당기고, 군더더기 없는 가벼운 반응형 UI를 사용자에게 빠르게 제공"**

---

## 2. 백엔드 및 AI (Backend & AI)

### 🐍 Python + Flask + Gunicorn (WSGI)
* **🛑 직면한 문제:** AI(Gemini) API 연동에 최적화된 언어가 필요했으며, 한 번에 하나의 요청만 처리하는 기본 개발용 서버로는 트래픽 급증을 감당할 수 없었습니다.
* **⚖️ 대안 비교:** 
  * 프레임워크: Spring Boot/Django(무거움) vs. **Flask(API 중계 최적화, 경량)**
  * 웹 서버: 내장 Werkzeug vs. **Gunicorn(멀티 워커 프로세스 동시성 처리)**
* **🎯 의사결정:** 컨테이너의 무게를 줄이기 위해 경량 웹 프레임워크인 `Flask`를 선택하고, 수많은 동시 접속 요청을 분산 처리해 주는 `Gunicorn`을 결합하여 백엔드의 동시성 처리 능력을 확보했습니다.
* **💎 창출 가치:** **"가벼운 컨테이너로 서버 자원을 아끼면서도, 수백 명의 동시 접속 요청을 다운되지 않고 안정적으로 처리하는 튼튼한 백엔드 구축"**

### 🧠 Google Gemini API (2.5 Flash)
* **🛑 직면한 문제:** 사주풀이 로직 처리에 LLM이 필수적이나, 영속적인 포트폴리오 운영과 비용 최적화(Cost Optimization)를 위해 API 과금을 철저히 통제해야 했습니다.
* **⚖️ 대안 비교:** OpenAI ChatGPT(대중적이나 호출 비용 발생) vs. **Gemini 2.5 Flash(무료 할당량 및 압도적 텍스트 처리 속도)**
* **🎯 의사결정:** 처리 속도가 매우 빠르면서도 넉넉한 무료 할당량을 제공하는 `Gemini 2.5 Flash` 모델을 채택하고, 프롬프트 엔지니어링을 고도화하여 토큰 낭비를 차단했습니다.
* **💎 창출 가치:** **"시스템 유지보수 비용을 0원으로 통제하면서도, 사용자들에게 기다림 없는 재치 있는 맞춤형 AI 사주 결과를 제공"**

---

## 3. 데이터베이스 및 성능 최적화 (Database & Optimization)

### 💾 MySQL 8.0 & K8s Persistent Volume
* **🛑 직면한 문제:** 컨테이너는 기본적으로 휘발성(Stateless)이므로, 파드가 재시작되거나 삭제되면 내부의 사용자 사주 기록이 모두 증발합니다. 또한, 엔터프라이즈급 상태 유지(Stateful) 아키텍처를 증명하기 위한 최적의 DB 엔진이 필요했습니다.
* **⚖️ 대안 비교:**
  * **PostgreSQL:** 복잡한 조인 등 강력한 기능을 제공하나, 본 프로젝트의 가벼운 '사주 보관함' 스키마에는 다소 무거운 오버엔지니어링 요소가 될 수 있습니다.
  * **MariaDB:** MySQL의 포크(Fork) 모델로 가볍고 우수하지만, 글로벌 엔터프라이즈 환경에서의 표준 점유율과 트러블슈팅(Troubleshooting) 레퍼런스의 방대함 측면을 고려해야 했습니다.
  * **MySQL 8.0:** 가장 압도적인 커뮤니티와 레퍼런스를 보유하며, K8s PV 연동 및 커넥션 풀(DBUtils) 구성에 있어 안정성이 완벽히 검증된 모델입니다.
* **🎯 의사결정:** 인프라 고도화(HA, GitOps 등) 검증에 자원을 집중하기 위해, 가장 대중적이고 예측 가능한 `MySQL`을 클러스터 내부에 배포하고 K8s PV(Persistent Volume)를 마운트하여 영속성을 확보했습니다.
* **💎 창출 가치:** **"어떤 장애가 발생하더라도 전 세계에서 가장 검증된 안정적인 DB 엔진과 쿠버네티스의 영구 볼륨(PV)이 결합되어, 사용자의 데이터를 절대 잃어버리지 않는 철벽같은 금고 완성"**

### 🔗 DBUtils (커넥션 풀)
* **🛑 직면한 문제:** 동시 접속자가 500명으로 급증하자, 매 요청마다 MySQL 커넥션을 새로 맺고 끊는 비용이 누적되어 병목(p90 응답 지연 802ms)이 발생했습니다.
* **⚖️ 대안 비교:** 매 요청 커넥션 생성(동시 요청 시 경합 발생) vs. **DBUtils(미리 생성된 커넥션 풀 재사용)**
* **🎯 의사결정:** 인프라 자원을 무작정 늘리는 대신, 애플리케이션 레벨에 `DBUtils`를 도입해 DB 커넥션을 재사용하는 구조로 로직을 최적화했습니다.
* **💎 창출 가치:** **"서버 스펙업(비용 증가) 없이 코드 튜닝만으로 시스템 처리 속도(TPS)를 95% 폭발적으로 향상시켜, 수백 명이 동시에 접속해도 2배 빠르게 응답"**

---

## 4. 인프라 및 모니터링 (Infrastructure & Monitoring)

### 🖥️ Ubuntu 22.04 LTS + Kubernetes (kubeadm)
* **🛑 직면한 문제:** 클라우드 대여 없이 로컬 PC 자원만으로 실무 수준의 인프라를 통제해야 했으며, 기존 서버 생태계(x86_64)와 충돌하는 ARM64 환경의 제약을 극복해야 했습니다.
* **⚖️ 대안 비교:** EKS/GKE(관리형, 내부 동작 파악 어려움) vs. **kubeadm(바닥부터 직접 구축, 제어 평면 완전 통제)**
* **🎯 의사결정:** 호환성이 가장 뛰어난 `Ubuntu 22.04 LTS` 환경 위에 `kubeadm`을 사용하여 제어 평면(Control Plane)부터 프로비저닝하고, 프론트엔드와 백엔드 모두 ARM64 플랫폼 타겟으로 이미지를 자체 빌드하여 제약을 돌파했습니다.
* **💎 창출 가치:** **"클라우드 서비스에 기대지 않고 쿠버네티스의 두뇌부터 발끝까지 완벽하게 통제하는 진짜 인프라 장악력 입증"**

### 🐳 Containerd (CRI)
* **🛑 직면한 문제:** 제한된 가상 머신(VM) 자원 안에서 파드를 구동해야 하므로, 불필요한 리소스 오버헤드를 극단적으로 줄여야 했습니다.
* **⚖️ 대안 비교:** Docker Engine(무겁고 dockershim 통역기 필요) vs. **Containerd(K8s 표준 인터페이스 직접 통신, 가벼움)**
* **🎯 의사결정:** 통신 단계를 단축하기 위해 무거운 Docker Engine을 거치지 않고 `Containerd`를 런타임으로 전면 채택했습니다.
* **💎 창출 가치:** **"제한된 로컬 가상 환경에서도 시스템 자원 낭비를 줄여, 컨테이너(서버)가 훨씬 빠르고 가볍게 실행되는 아키텍처 최적화 달성"**

### 📊 Metrics Server
* **🛑 직면한 문제:** 트래픽 폭주 시 파드를 자동으로 늘려주는 HPA(Horizontal Pod Autoscaler)를 작동시키고, 프론트엔드의 '인프라 무드등(CPU 시각화)' 기능을 구현하기 위한 메트릭 수집기가 필요했습니다.
* **⚖️ 대안 비교:** Prometheus + Grafana(매우 정밀하나 아키텍처 대비 무거운 오버엔지니어링) vs. **Metrics Server(K8s 코어 메트릭만 가볍게 수집)**
* **🎯 의사결정:** 한정된 온프레미스 자원을 낭비하지 않기 위해 목적에 부합하는 가벼운 `Metrics Server`를 도입했습니다.
* **💎 창출 가치:** **"무거운 모니터링 툴 없이도, 트래픽 폭주 시 서버를 자동으로 늘려주고 사용자에게 현재 서버의 부하 상태를 실시간으로 보여주는 가성비 극강의 모니터링 환경 구축"**

### 🚥 Ingress-Nginx & MetalLB (LoadBalancer)
* **🛑 직면한 문제:** 프론트엔드와 백엔드를 각각 NodePort로 노출하면 관리가 복잡하며, 특정 노드(VM)가 다운될 경우 파드가 대피해도 사용자는 죽은 IP로 접근하려다 서비스 불가(에러)를 겪게 됩니다.
* **⚖️ 대안 비교:**
  * 라우팅: 서비스별 포트 개방 vs. **Ingress-Nginx(L7 애플리케이션 계층 단일 진입점 라우팅)**
  * 장애 대응: NodePort(IP 종속, 수동 DNS 변경 필요) vs. **MetalLB(가상 IP 할당, 동적 라우팅)**
* **🎯 의사결정:** `Ingress-Nginx`로 내부 트래픽을 안전하게 제어하고, 클라우드 환경과 동일한 구조적 유연성을 위해 `MetalLB`를 도입해 가상 IP(VIP)를 할당했습니다.
* **💎 창출 가치:** **"물리 서버 한 대가 고장 나서 꺼져버려도 알아서 정상 서버로 트래픽을 돌려주어, 사용자는 아무런 에러 없이 끊김 없는 서비스 이용 가능"**

### 🤖 Ansible
* **🛑 직면한 문제:** 고가용성 검증을 위해 노드를 셧다운하거나 재부팅할 때마다, 엉킨 네트워크를 청소하고 복구하는 수많은 명령어를 수동으로 입력해야 했습니다.
* **⚖️ 대안 비교:** 수동 스크립트(오류 처리 어려움) vs. **Ansible(멱등성 보장, 선언적 IaC 자동화)**
* **🎯 의사결정:** 복구 태스크를 코드로 선언하고 실행 결과를 명확히 보장하는 `Ansible Playbook`을 도입했습니다.
* **💎 창출 가치:** **"재난 상황에서도 당황하지 않고 단일 명령어 한 줄(`ansible-playbook ...`)만으로 클러스터 전체를 원래의 건강한 상태로 100% 자동 복원"**

---

## 5. 배포 자동화 및 검증 (CI/CD & Testing)

### 🏃‍♂️ GitLab Runner (Docker Executor & DinD)
* **🛑 직면한 문제:** 퍼블릭 클라우드(GitHub Actions)를 사용할 수 없는 환경에서, 자체적으로 도커 이미지를 빌드할 인프라가 필요했습니다.
* **⚖️ 대안 비교:** 퍼블릭망 CI(보안 및 통신 제약) vs. **GitLab Runner(온프레미스 자체 구축)**
* **🎯 의사결정:** 클러스터 외부의 독립된 가상 머신에 `GitLab Runner`를 설치하고, `Privileged` 모드를 통한 DinD(Docker-in-Docker) 환경을 구성하여 ARM64 호환 도커 이미지를 성공적으로 자체 빌드해 냈습니다.
* **💎 창출 가치:** **"퍼블릭 클라우드 CI(GitHub Actions 등)에 의존하지 않고, 온프레미스 내부에 자체 구축한 GitLab Runner로 컨테이너 이미지를 자동 빌드하는 독립형 CI 파이프라인 구축"**

### 🐙 GitLab CE & ArgoCD (GitOps)
* **🛑 직면한 문제:** CI 서버가 클러스터에 배포 권한을 직접 가지면 관리자 키(Kubeconfig)가
  노출되는 보안 취약점이 생기며, 애플리케이션 매니페스트를 어떻게 패키징하고 관리할지에 대한
  구조적 고민이 필요했습니다.
* **⚖️ 대안 비교:**
  * 배포 방식: Push 방식(보안 취약) vs. **Pull 방식(ArgoCD, 높은 보안성 및 자동 복구)**
  * 패키징: Helm(템플릿 추상화) vs. **Raw YAML(K8s 리소스의 명시적 통제 및 이해)**
* **🎯 의사결정:** 독립된 서버의 `GitLab CE`와 클러스터 내부의 `ArgoCD`를 결합하여 완벽한
  Pull 방식의 GitOps를 달성했습니다. 매니페스트 패키징 방식으로는 Helm 대신 Raw YAML을 채택했는데, 이는 AI(바이브 코딩)를 활용해 개발 생산성을 높이면서도 인프라의 뼈대만큼은 블랙박스에 맡기지 않고 스스로 한 번 통제해보고자 의도적으로 선택했습니다. 아래에서 그 이유를 상세히 설명합니다.
* **💎 창출 가치:** **"사람의 개입 없이 무중단으로 코드가 자동 배포되며, K8s 리소스 구조를
  날것 그대로 투명하게 통제하는 안전한 인프라 운영 환경 제공"**

<details>
<summary><b>💡 Deep Dive: Helm 대신 순수 K8s 매니페스트(Raw YAML)를 채택한 이유</b></summary>
<br>

본 프로젝트는 패키지 매니저인 Helm을 도입하지 않고, 순수 K8s 매니페스트(Raw YAML) 레벨에서 인프라를 통제하는 방식을 채택했습니다.

Helm은 `values.yaml`을 활용해 dev/staging/prod 등 다중 환경(Multi-Environment)에
동일한 애플리케이션을 재사용하고 배포할 때 강력한 이점을 제공하는 실무 표준 도구입니다.
하지만 단일 온프레미스 클러스터로 운영되는 본 프로젝트의 환경을 고려할 때, Helm 차트(Chart)를
구성하고 관리하는 것은 오히려 불필요한 오버엔지니어링(Over-engineering)이 될 수 있다고
판단했습니다.

무엇보다 이 결정의 핵심은 '추상화(Abstraction) 이면의 K8s 기본기(Primitives) 장악'에
있습니다. Helm이 편리하게 대신 구성해 주는 Deployment, Service, Ingress, PV/PVC, HPA 등의
리소스 구조와 상호 연결 고리를 날것(Raw) 그대로 마주하고 직접 검증하며 트러블슈팅해 봄으로써, 클라우드
네이티브 아키텍처의 근간을 완벽하게 이해하고 통제할 수 있는 기술적 기반을 다졌습니다.

| 비교 척도 | Raw YAML (✅ 채택) | Helm (미채택) | 아키텍트의 판단 기준 |
| :--- | :--- | :--- | :--- |
| **아키텍처 가시성** | 모든 리소스 스펙이 직관적으로 100% 노출됨 | 템플릿화되어 렌더링 전까지 내부 구조 파악이 어려움 | 인프라 구조의 완벽한 이해와 멱등성 통제가 최우선 과제임 |
| **환경 복잡도** | 단일 클러스터 환경 관리에 최적화됨 | 다중 환경(dev/prod) 분리 및 변수 관리에 강점 | 현재 단일 온프레미스 망이므로 템플릿 재사용의 실익이 적음 |
| **유지보수 비용** | 초기 작성 비용은 높으나 직관적인 수정 가능 | 차트(Chart) 구조 및 템플릿 문법 관리 부담 발생 | 프로젝트 규모 대비 불필요한 관리 포인트(Chart) 생성 방지 |

</details>

### 📊 k6 (성능 부하 테스트)
* **🛑 직면한 문제:** K8s HPA의 동작과 애플리케이션의 한계 지점을 단순히 감이 아닌, TPS와 응답시간 같은 정량적 수치로 증명해야 했습니다.
* **⚖️ 대안 비교:** JMeter(GUI 기반, 무거운 JVM 리소스 소모) vs. **k6(스크립트 기반, 가볍고 직관적 출력)**
* **🎯 의사결정:** 시스템 리소스 소모가 적고, 터미널에서 즉시 에러율과 TPS를 확인할 수 있는 JavaScript 기반의 `k6`를 채택했습니다.
* **💎 창출 가치:** **"500명이 동시에 로그인하는 트래픽 스파이크 상황에서도 단 1건의 에러(0.00%)도 발생하지 않는 탄탄한 시스템임을 숫자로 완벽하게 입증"**

---
### 🔗 바로가기
[← 🎯 Project Story & Features (기획 의도 및 주요 서비스)](https://github.com/msp-architect-2026/kim-taeseung/wiki/Project-Story-and-Features) | [목록](Home) | [🏛️ Architecture (아키텍처 설계 및 트래픽 흐름) →](https://github.com/msp-architect-2026/kim-taeseung/wiki/Architecture)