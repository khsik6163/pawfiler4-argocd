# pawfiler4-argocd

> PawFiler 서비스의 EKS 클러스터 GitOps 저장소입니다.  
> ArgoCD ApplicationSet으로 애플리케이션·인프라 전체를 선언적으로 관리합니다.

---

## 프로젝트 소개

PawFiler는 반려동물 커뮤니티 플랫폼으로, 퀴즈·커뮤니티·AI 챗봇·영상 분석 등의 서비스를 제공합니다.  
이 저장소는 인프라 코드(Terraform)와 분리된 **GitOps 전용 저장소**로, Kubernetes 매니페스트 변경이 ArgoCD를 통해 자동으로 클러스터에 반영됩니다.

> 애플리케이션 소스 및 Terraform 코드 → [`pawfiler4`](https://github.com/vanillaturtlechips/pawfiler4)

---

## 기술 스택

![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?style=flat&logo=argo&logoColor=white)
![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat&logo=kubernetes&logoColor=white)
![AWS EKS](https://img.shields.io/badge/AWS_EKS-FF9900?style=flat&logo=amazonaws&logoColor=white)
![Istio](https://img.shields.io/badge/Istio-466BB0?style=flat&logo=istio&logoColor=white)
![Karpenter](https://img.shields.io/badge/Karpenter-FF9900?style=flat&logo=amazonaws&logoColor=white)
![Prometheus](https://img.shields.io/badge/Prometheus-E6522C?style=flat&logo=prometheus&logoColor=white)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)
![OpenTelemetry](https://img.shields.io/badge/OpenTelemetry-000000?style=flat&logo=opentelemetry&logoColor=white)

---

## 전체 아키텍처

```
┌─────────────────────────────────────────────────────────────────┐
│                        GitHub (이 저장소)                        │
│              코드 변경 → PR → main 머지                          │
└────────────────────────┬────────────────────────────────────────┘
                         │ auto-sync (selfHeal: true)
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                     ArgoCD ApplicationSet                        │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │   services   │  │ infrastructure│  │       system         │  │
│  │  (pawfiler   │  │ (istio/ingress│  │ (prometheus, otel,   │  │
│  │   /admin ns) │  │  /karpenter) │  │  external-secrets)   │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────────┐
│                        AWS EKS Cluster                           │
│                                                                  │
│  ┌─────────────── pawfiler namespace ────────────────────────┐  │
│  │  auth  user  quiz  community  chat-bot  video-analysis    │  │
│  │  ai-orchestration (KubeRay RayService / GPU)             │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌──── admin ns ────┐  ┌──── istio-system ────────────────────┐ │
│  │  admin service   │  │  mTLS / VirtualService / JWT Auth   │ │
│  └──────────────────┘  └─────────────────────────────────────┘ │
│                                                                  │
│  ┌────────────────── monitoring namespace ───────────────────┐  │
│  │  Prometheus ──remote_write──► AMP (장기 보관)             │  │
│  │  OTel Collector ──► Loki (로그) + Tempo (트레이스)        │  │
│  │  Grafana ──query──► AMP / Loki / Tempo                   │  │
│  │  AIOps Agent (Bedrock Claude) ──► Slack / SNS 알림       │  │
│  └───────────────────────────────────────────────────────────┘  │
│                                                                  │
│  ┌─── karpenter ns ──────────────────────────────────────────┐  │
│  │  NodePool (Spot: t3.medium / t3.large / t3a.medium)       │  │
│  └───────────────────────────────────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## 주요 컴포넌트

### GitOps (ArgoCD ApplicationSet)

| ApplicationSet | 관리 경로 | 네임스페이스 |
|---|---|---|
| `pawfiler-services` | `apps/services/*` (admin 제외) | `pawfiler` |
| `pawfiler-admin` | `apps/services/admin` | `admin` |
| `pawfiler-istio` | `infrastructure/istio` | `istio-system` |
| `pawfiler-ingress` | `infrastructure/ingress` | `pawfiler` |
| `pawfiler-karpenter` | `infrastructure/karpenter` | `karpenter` |
| `pawfiler-monitoring` | `infrastructure/observability/{loki,grafana,aiops,tempo}` | `monitoring` |
| `pawfiler-system` | `infrastructure/observability/{prometheus,otel-collector}`, `infrastructure/external-secrets` | `argocd` |

### 서비스 메시 (Istio)

- **mTLS PeerAuthentication** — 서비스 간 통신 STRICT 모드 암호화
- **VirtualService** — 서비스 라우팅 및 트래픽 관리
- **JWT RequestAuthentication + AuthorizationPolicy** — 인증된 요청만 허용

### 노드 오토스케일링 (Karpenter)

- Spot 전용 NodePool (`t3.medium` / `t3.large` / `t3a.medium`)
- `WhenEmptyOrUnderutilized` consolidation, `consolidateAfter: 30s`
- **VPC CNI Prefix Delegation** — 노드당 최대 파드 수 17개 → **110개** (6배 향상)
- Karpenter 단일 관리로 Cluster Autoscaler 이중화 제거, 월 **~$60 비용 절감**

### Observability 스택

| 컴포넌트 | 역할 |
|---|---|
| kube-prometheus-stack | 메트릭 수집 + AMP `remote_write` |
| AMP (Amazon Managed Prometheus) | 메트릭 장기 보관 |
| Grafana | 대시보드 4종 (infra / overview / services / traces) |
| Loki | OTel Collector → Loki 로그 파이프라인 |
| Tempo | Istio → OTel Collector → Tempo 분산 트레이싱 |
| OTel Collector | 로그·트레이스 수집 파이프라인 |
| AIOps Agent | Amazon Bedrock(Claude) 기반 이상 탐지 + Slack / SNS 알림 |

### 시크릿 관리 (External Secrets Operator)

- AWS Secrets Manager → Kubernetes Secret 자동 동기화
- ClusterSecretStore — IRSA(IAM Roles for Service Accounts) 기반 인증

---

## 디렉토리 구조

```
pawfiler4-argocd/
├── applicationset.yaml              # ArgoCD ApplicationSet 전체 정의
├── apps/
│   ├── base/                        # 공통 Kustomize base
│   └── services/
│       ├── auth/
│       ├── user/
│       ├── quiz/
│       ├── community/
│       ├── chat-bot/
│       ├── video-analysis/
│       ├── ai-orchestration/        # KubeRay RayService (GPU 워크로드)
│       └── admin/                   # admin namespace 분리 배포
└── infrastructure/
    ├── istio/                       # VirtualService, PeerAuthentication, AuthorizationPolicy
    ├── ingress/                     # AWS ALB Ingress
    ├── karpenter/                   # NodePool, EC2NodeClass
    ├── external-secrets/            # ClusterSecretStore, ExternalSecret
    └── observability/
        ├── prometheus/              # kube-prometheus-stack (Helm) + AMP remote_write
        ├── grafana/                 # Grafana + 대시보드 ConfigMap
        ├── loki/                    # Loki 로그 저장소
        ├── tempo/                   # Tempo 분산 트레이싱
        ├── otel-collector/          # OpenTelemetry Collector
        └── aiops/                   # AIOps 에이전트 (Bedrock Claude)
```

---

## 주요 기술적 의사결정

### Helm → ArgoCD 이관

Terraform `helm_release`로 관리하던 kube-prometheus-stack, Grafana를 ArgoCD Application으로 이관했습니다.  
팀원 다수가 동시에 `terraform apply` 실행 시 Helm state 충돌이 발생하는 문제를 해결했습니다.

### Karpenter `prune: false`

Karpenter NodePool / EC2NodeClass는 ApplicationSet에서 `prune: false`로 설정합니다.  
ArgoCD sync 중 실수로 노드 자원이 삭제되는 상황을 방지하기 위한 안전장치입니다.

### VPC CNI Prefix Delegation

t3.medium의 기본 파드 한도(17개)로 인해 DaemonSet이 Pending 상태에 빠지는 문제를 해결했습니다.  
Prefix Delegation 활성화로 노드당 최대 110파드까지 수용 가능하도록 개선했습니다.

---

## 관련 저장소

| 저장소 | 역할 |
|---|---|
| [`pawfiler4`](https://github.com/vanillaturtlechips/pawfiler4) | 애플리케이션 소스코드 + Terraform (EKS, VPC, IAM, AMP 등) |
| `pawfiler4-argocd` (이 저장소) | Kubernetes 매니페스트 GitOps |
