# 📚 Kube-Fortune Wiki

## 🏠 Home
* [1. 프로젝트 개요 (Overview)](Home#1-프로젝트-개요-overview)
* [2. 기획 의도 및 핵심 목표 (Core Objectives)](Home#2-기획-의도-및-핵심-목표-core-objectives)
* [3. 주요 서비스 및 화면 구성 (Features & UI)](Home#3-주요-서비스-및-화면-구성-features--ui)
* [4. 기술 스택 (Tech Stack)](Home#4-기술-스택-tech-stack)
* [5. 프로젝트 문서 목차 (Wiki Index)](Home#5-프로젝트-문서-목차-wiki-index)

## 🛠️ Tech Stack & Decisions
* [1. 인프라 및 컨테이너 오케스트레이션 (Infrastructure)](Tech-Stack-and-Decisions#1-인프라-및-컨테이너-오케스트레이션-infrastructure)
* [2. CI/CD 및 배포 자동화 (GitOps)](Tech-Stack-and-Decisions#2-cicd-및-배포-자동화-gitops)
* [3. 네트워크 및 보안 (Network & Security)](Tech-Stack-and-Decisions#3-네트워크-및-보안-network--security)
* [4. 애플리케이션 아키텍처 (Application MSA)](Tech-Stack-and-Decisions#4-애플리케이션-아키텍처-application-msa)
* [5. 외부 서비스 연동 (External Service)](Tech-Stack-and-Decisions#5-외부-서비스-연동-external-service)

## 🏛️ Architecture
* [1. 전체 시스템 아키텍처 도면](Architecture#1-전체-시스템-아키텍처-도면)
* [2. MSA (Microservices Architecture) 구조 상세](Architecture#2-msa-microservices-architecture-구조-상세)
* [3. 네트워크 및 트래픽 흐름 (Traffic Flow)](Architecture#3-네트워크-및-트래픽-흐름-traffic-flow)
* [4. 아키텍처 설계 시 주요 고려사항](Architecture#4-아키텍처-설계-시-주요-고려사항)
* [5. API 명세 및 데이터베이스 스키마 (API & Database Schema)](Architecture#5-api-명세-및-데이터베이스-스키마-api--database-schema)
* [6. Architectural Decisions & Trade-offs (아키텍처적 의사결정)](Architecture#6-architectural-decisions--trade-offs-아키텍처적-의사결정)

## 🚀 CI/CD Pipeline
* [1. 전체 파이프라인 아키텍처 (Pipeline Flow)](CI-CD-Pipeline#1-전체-파이프라인-아키텍처-pipeline-flow)
* [2. Continuous Integration (CI): GitLab Runner](CI-CD-Pipeline#2-continuous-integration-ci-gitlab-runner)
* [3. Continuous Deployment (CD): ArgoCD 기반 GitOps](CI-CD-Pipeline#3-continuous-deployment-cd-argocd-기반-gitops)

## 🔥 Troubleshooting
* [Issue 1. AI 응답 잘림 및 프롬프트 누수 방어](Troubleshooting#issue-1-ai-응답-잘림truncation-및-ui-렌더링-실패-현상)
* [Issue 2. 폐쇄망 BuildKit 인증 및 HTTPS 장애](Troubleshooting#issue-2-온프레미스-dind-환경의-buildkit-레지스트리-인증-및-https-통신-거부-장애)
* [Issue 3. GitOps 매니페스트 동기화 누락 및 443 차단](Troubleshooting#issue-3-gitops-매니페스트-동기화sed-누락-및-443-포트-차단-장애)
* [Issue 4. GitOps 선언적 배포와 Secret 보안 충돌](Troubleshooting#issue-4-gitops-선언적-배포-원칙과-secret-보안-관리의-충돌-해결)
* [Issue 5. CNI 부팅 레이스 컨디션 및 ArgoCD 연결 장애](Troubleshooting#issue-5-cniflannel-부팅-레이스-컨디션에-의한-argocd-연결-장애)
* [Issue 6. Containerd 403 장애 및 ImagePull 인증 에러](Troubleshooting#issue-6-containerd-보안-정책-충돌-및-imagepull-인증-에러-403-forbidden)
* [Issue 7. CNI 데드락 및 노드 재부팅 장애 자동 복구](Troubleshooting#issue-7-노드-재부팅-시-cni-네트워크-데드락-및-연쇄-통신-장애-coredns-metrics-server-해결-및-iac-자동화)

## 📈 Scenario & Testing
* [🚀 부하 테스트 (Load Testing)](Scenario-and-Testing#부하-테스트-load-testing)
* [🛡️ 고가용성 테스트 (HA & Failover)](https://github.com/msp-architect-2026/kim-taeseung/wiki/Scenario-and-Testing#%EF%B8%8F고가용성-테스트-ha--failover-testing)
* [📊 자원 사용량 분석 (Resource Analysis)](Scenario-and-Testing#자원-사용량-분석-resource-analysis)

## ⚡ Performance Improvement
* [🔧 DB 커넥션 풀(Connection Pool) 도입](https://github.com/msp-architect-2026/kim-taeseung/wiki/Performance-Improvement#-개선-1-db-커넥션-풀connection-pool-도입)
* [🔧 StatefulSet 재배치 지연 자동화](https://github.com/msp-architect-2026/kim-taeseung/wiki/Performance-Improvement#-개선-2-statefulset-재배치-지연-자동화)
* [🔧 MetalLB 도입](https://github.com/msp-architect-2026/kim-taeseung/wiki/Performance-Improvement#-개선-3-metallb-도입--etchosts-고정-설정-한계-해소)

## 📝 Meetings & Feedback
* [📅 주간 회의록 (Weekly Sync)](Meetings-and-Feedback#주간-회의록-weekly-sync)
* [💡 멘토링 및 리뷰 (Mentoring & Review)](Meetings-and-Feedback#멘토링-및-리뷰-mentoring--review)
* [✅ 피드백 반영 및 개선 (Action Items)](Meetings-and-Feedback#피드백-반영-및-개선-action-items)