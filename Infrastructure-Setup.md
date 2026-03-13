# 🖥️ Infrastructure Setup (클러스터 구성 및 환경 명세)

본 프로젝트는 온프레미스(On-Premise) 환경을 모사하기 위해, 단일 호스트 내에 가상화 기술을 적용하여 독립적인 Kubernetes 클러스터와 CI/CD 서버를 구축했습니다.  
단순히 K8s를 설치하는 것에 그치지 않고, 제한된 자원을 효율적으로 분배하는 용량 산정(Capacity Planning)과 클라우드 수준의 **동적 스토리지 프로비저닝**을 자체 구현하여 엔터프라이즈 인프라 설계 역량을 증명합니다.

---

## 🏗️ 1. 인프라 환경 및 토폴로지 개요

클라우드 관리형 서비스(EKS, GKE 등)에 의존하지 않고, 가상 머신(VM)을 직접 할당하여 제어 평면(Control Plane)과 데이터 평면(Data Plane)을 완벽히 분리 구성했습니다.

- **Hypervisor:** UTM Virtualization
- **Architecture:** ARM64 (aarch64) 기반 멀티 아키텍처 환경
- **OS:** Ubuntu 22.04.5 LTS
- **Network:** `192.168.64.0/24` (VM 간 내부 통신 및 외부 NAT 통신 통합망)

---

## 📊 2. 클러스터 노드 명세 및 자원 할당 (Capacity Planning)

안정적인 서비스 배포와 무거운 CI/CD 파이프라인 구동을 위해 총 4대의 가상 머신을 논리적/물리적으로 분할했습니다. 각 노드의 역할(Role)에 맞춰 CPU, RAM, Disk 자원을 전략적으로 차등 할당했습니다.

| Role (역할) | Hostname | vCPU | RAM | Disk | Description & Planning |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Control Plane** | `k8s-master` | 2 Core | 4 GB | 40 GB | K8s API Server 및 etcd의 안정적인 구동을 위한 최적 자원 할당 |
| **Worker Node 1** | `k8s-worker1` | 2 Core | 4 GB | 40 GB | 프론트/백엔드 애플리케이션 파드 구동 및 로드밸런싱(MetalLB) 대상 |
| **Worker Node 2** | `k8s-worker2` | 2 Core | 4 GB | 40 GB | 트래픽 분산 및 Stateful 파드(MySQL), 동적 스토리지 호스팅 전담 |
| **CI/CD Server** | `gitlab-server` | 2 Core | **8 GB** | **60 GB** | 무거운 DinD(Docker-in-Docker) 기반의 이미지 자체 빌드 부하를 감당하기 위한 고사양 집중 할당 |

---

## ⚙️ 3. 클러스터 프로비저닝 핵심 설정

인프라 구축 과정에서 시스템 리소스 오버헤드를 줄이고 네트워크 충돌을 막기 위해 적용한 핵심 설정 내역입니다.

### A. 컨테이너 런타임 최적화 (Containerd)

Kubernetes 표준 런타임인 **Containerd**를 채택하여 무거운 도커 엔진을 덜어냈습니다. 또한, Systemd Cgroup 드라이버를 활성화하여 Kubelet과의 리소스 관리 주체를 일치시켜 안정성을 높였습니다.

```toml
# /etc/containerd/config.toml (일부 발췌)
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
  SystemdCgroup = true
```

### B. 네트워크 대역 분리 및 Flannel CNI

가상 머신이 사용하는 호스트 네트워크 대역(`192.168.64.0/24`)과의 라우팅 충돌(Overlap)을 방지하기 위해, 파드 네트워크(Pod CIDR)를 `10.244.0.0/16`으로 명시적으로 분리하여 `kubeadm`을 초기화했습니다. 이후 제한된 VM 환경에서 오버헤드가 가장 적고 직관적인 Flannel을 CNI 플러그인으로 채택해 통신망을 완성했습니다.

```bash
# Master Node 초기화 명령어
kubeadm init \
  --apiserver-advertise-address=192.168.64.10 \
  --pod-network-cidr=10.244.0.0/16
```

---

## 💾 4. 스토리지 프로비저닝 (Persistent Storage Setup)

> "온프레미스 환경에서의 동적 스토리지(Dynamic Provisioning) 모사"

K8s 클러스터 내부의 MySQL 데이터 영속성을 보장하기 위해, 관리자가 일일이 경로를 지정해야 하는 원시적인 수동 `hostPath` 방식을 배제하고 Rancher의 `local-path-provisioner`를 도입했습니다.

**프로비저닝 동작 흐름 (Workflow):**

1. 개발자가 애플리케이션 배포 시 `PVC(PersistentVolumeClaim)` 리소스를 클러스터에 요청합니다.
2. `local-path` StorageClass가 이를 즉시 감지하여 프로비저닝 파이프라인을 트리거합니다.
3. 지정된 타겟 노드(`k8s-worker2`)의 로컬 경로(`/opt/local-path-provisioner/`) 하위에 고유한 디렉토리를 자동으로 생성하고 PV를 바인딩합니다.

**물리적 프로비저닝 결과 명세:**

| 항목 | 내용 |
| :--- | :--- |
| Provisioner | `rancher.io/local-path` |
| StorageClass | `local-path` |
| 마운트 경로 | `/opt/local-path-provisioner/pvc-{uid}_kube-fortune_mysql-pvc` |
| 할당 노드 | `k8s-worker2` (Node Affinity 고정) |
| 용량 | 1Gi |
| Access Mode | RWO (ReadWriteOnce) |

---

## 🤖 5. 인프라 운영 및 복구 자동화 (IaC)

구성된 노드 환경은 일회성 수동 설치로 끝나는 것이 아니라, `k8s-node-recovery.yml` Ansible Playbook을 통해 인프라로서의 코드(IaC) 상태로 엄격하게 관리됩니다.

해당 Playbook은 재난 복구(DR) 시나리오나 노드 재부팅 시 발생하는 인프라 꼬임 현상을 자동으로 해결할 수 있도록 아래와 같은 복구 파이프라인으로 설계 및 구성되었습니다.

1. **Network Cleanup:** 엉킨 CNI 브릿지 인터페이스 초기화 및 IP 테이블 정리
2. **Core Component Restart:** K8s DNS(CoreDNS) 및 네트워크 라우팅(kube-proxy) 파드 재시작
3. **Application Sync:** ArgoCD 파드 강제 복구 및 애플리케이션 상태 동기화 트리거

```bash
# 클러스터 자동 복구 명령어
ansible-playbook -i ansible/hosts.ini ansible/k8s-node-recovery.yml
```

---
### 🔗 바로가기
[← 🏛️ Architecture (아키텍처 설계 및 트래픽 흐름)](https://github.com/msp-architect-2026/kim-taeseung/wiki/Architecture) | [목록](Home) | [🚀 CI/CD Pipeline (배포 자동화 및 GitOps)] →](https://github.com/msp-architect-2026/kim-taeseung/wiki/CI-CD-Pipeline)