# 🖥️ Infrastructure Setup (클러스터 구성 및 환경 명세)

본 프로젝트는 온프레미스(On-Premise) 환경을 모사하기 위해, 단일 호스트 내에 가상화 기술을 적용하여 독립적인 Kubernetes 클러스터와 CI/CD 서버를 구축했습니다.

---

## 1. 인프라 환경 개요

클라우드 프로비저닝(EKS, GKE 등)에 의존하지 않고, 가상 머신(VM)을 직접 할당하여 제어 평면(Control Plane)과 데이터 평면(Data Plane)을 분리 구성함으로써 인프라 제어 역량을 검증했습니다.

- **Hypervisor:** UTM Virtualization  
- **Architecture:** ARM64 (aarch64) 기반 멀티 아키텍처 환경  
- **OS:** Ubuntu 22.04.5 LTS  
- **Network:** `192.168.64.0/24` (VM 간 내부 통신 및 외부 NAT 통신 통합망)

---

## 2. 노드 명세표 (Inventory)

안정적인 서비스 배포와 CI/CD 파이프라인 구동을 위해 총 4대의 가상 머신을 논리적/물리적으로 분할하여 구성했습니다.

| Role (역할) | Hostname | IP Address | OS & Arch | Description |
| :--- | :--- | :--- | :--- | :--- |
| **Control Plane** | `k8s-master` | 192.168.64.10 | Ubuntu 22.04 (ARM64) | API Server, Scheduler, etcd, Controller Manager |
| **Worker Node 1** | `k8s-worker1` | 192.168.64.11 | Ubuntu 22.04 (ARM64) | 애플리케이션 파드 구동 및 로드밸런싱 대상 |
| **Worker Node 2** | `k8s-worker2` | 192.168.64.12 | Ubuntu 22.04 (ARM64) | 트래픽 분산 및 고가용성(HA) 확보 |
| **CI/CD Server** | `gitlab-server` | 192.168.64.20 | Ubuntu 22.04 (ARM64) | GitLab CE 저장소 및 Runner (Docker Executor) 구동 |

---

## 3. 클러스터 프로비저닝 주요 설정

인프라 구축 과정에서 안정성을 확보하기 위해 적용한 핵심 설정 내역입니다.

---

### A. 컨테이너 런타임 (Container Runtime)

Kubernetes v1.24 이후 Docker 심(shim) 지원이 중단됨에 따라, 표준 런타임인 **containerd**를 채택했습니다. 또한, Systemd Cgroup 드라이버를 활성화하여 Kubelet과의 리소스 관리 주체를 일치시켰습니다.

```toml
# /etc/containerd/config.toml (일부 발췌)
[plugins."io.containerd.grpc.v1.cri".containerd.runtimes.runc.options]
  SystemdCgroup = true
```

### B. Kubeadm 초기화 및 네트워크 대역 분리

가상 머신이 사용하는 호스트 네트워크 대역(`192.168.64.0/24`)과의 라우팅 충돌(Overlap)을 방지하기 위해, 파드 네트워크(Pod CIDR)를 명시적으로 분리하여 초기화했습니다.

```bash
# Master Node 초기화 명령어
kubeadm init \
  --apiserver-advertise-address=192.168.64.10 \
  --pod-network-cidr=10.244.0.0/16
```

### C. 파드 네트워크 구성 (Flannel CNI)
클러스터 내부 파드 간의 원활한 통신을 위해 가볍고 직관적인 **Flannel**을 CNI(Container Network Interface) 플러그인으로 채택했습니다. 

제한된 리소스를 가진 가상 머신(VM) 환경에서 네트워크 오버헤드를 최소화하기 위한 전략적 선택이며, Kubeadm 초기화 시 설정한 Pod CIDR(`10.244.0.0/16`)과 완벽하게 일치하도록 매니페스트를 구성하여 패킷 드랍이나 네트워크 대역 중첩(Overlap) 이슈를 원천 차단했습니다.