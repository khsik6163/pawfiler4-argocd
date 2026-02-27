# Kubernetes 매니페스트 구조

```
k8s/
├── kustomization.yaml              # 루트 Kustomize 설정
├── README.md                       # 전체 구조 설명
│
├── base/
│   ├── namespace.yaml              # pawfiler 네임스페이스
│   └── kustomization.yaml
│
├── gateway/
│   ├── gateway-api.yaml            # Gateway + HTTPRoute (ALB)
│   └── kustomization.yaml
│
└── services/
    ├── quiz/
    │   ├── deployment.yaml         # Quiz Service (Go + gRPC)
    │   ├── proxy.yaml              # Quiz Proxy (Node.js)
    │   ├── kustomization.yaml
    │   └── README.md
    │
    ├── community/
    │   ├── deployment.yaml         # Community Service (Go)
    │   ├── kustomization.yaml
    │   └── README.md
    │
    ├── video-analysis/
    │   ├── deployment.yaml         # Video Analysis (Python)
    │   ├── kustomization.yaml
    │   └── README.md
    │
    └── frontend/
        ├── deployment.yaml         # Frontend (React + Nginx)
        ├── kustomization.yaml
        └── README.md
```

## 배포 방법

### Kustomize 사용 (권장)
```bash
kubectl kustomize k8s/ | kubectl apply -f -
```

### 개별 서비스 배포
```bash
kubectl apply -k k8s/services/quiz/
kubectl apply -k k8s/services/community/
kubectl apply -k k8s/services/video-analysis/
kubectl apply -k k8s/services/frontend/
```

### ArgoCD 사용 (GitOps)
```bash
kubectl apply -f argocd/application.yaml
# Git push만으로 자동 배포
```

## Gateway API

**gateway/gateway-api.yaml** - 모든 라우팅 정의:
- **Gateway**: ALB 생성 (HTTP/HTTPS)
- **HTTPRoute (api.pawfiler.com)**:
  - /api/quiz → quiz-proxy:3001
  - /community → community-service:50053
  - /video → video-analysis-service:50054
- **HTTPRoute (pawfiler.com)**:
  - / → frontend:80

## 서비스 구성

각 서비스 폴더에는:
- `deployment.yaml`: Deployment + Service
- `kustomization.yaml`: Kustomize 설정
- `README.md`: 서비스 설명

자세한 내용은 각 서비스의 README.md를 참고하세요.

