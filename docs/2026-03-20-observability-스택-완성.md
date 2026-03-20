# Observability 스택 완성 (2026-03-20)

## 완료된 작업

### 1. kube-prometheus-stack etcd 크기 초과 문제 해결

**증상**: `pawfiler-system-prometheus` OutOfSync, 수시간 sync 실패
```
etcdserver: request is too large
```

**원인**: `kube-prometheus-stack` Application CRD가 status 필드 누적으로 etcd 1.5MB 한도 초과.

**해결**:
1. `applicationset.yaml`의 `pawfiler-system` ApplicationSet에 `ServerSideApply=true` 추가
2. `kube-prometheus-stack` Application에서 finalizer 제거 후 삭제 → 재생성
```bash
kubectl patch application kube-prometheus-stack -n argocd --type=json \
  -p='[{"op":"remove","path":"/metadata/finalizers"}]'
kubectl delete application kube-prometheus-stack -n argocd
kubectl annotate application pawfiler-system-prometheus -n argocd argocd.argoproj.io/refresh=hard --overwrite
```

### 2. Grafana IRSA + AMP 데이터소스 연결

**파일**: `infrastructure/observability/grafana/grafana.yaml`

- Grafana ServiceAccount에 IRSA 설정 (`pawfiler-grafana-amp` 역할)
- AMP 데이터소스 추가 (SigV4 인증)
- `GF_AUTH_SIGV4_AUTH_ENABLED=true` 환경변수 추가

```yaml
# ServiceAccount
eks.amazonaws.com/role-arn: arn:aws:iam::YOUR_AWS_ACCOUNT_ID:role/pawfiler-grafana-amp

# AMP 데이터소스
- name: AMP
  type: prometheus
  url: https://aps-workspaces.ap-northeast-2.amazonaws.com/workspaces/ws-0f0a9920-3ba9-4e8e-98e0-d36bfc945836
  jsonData:
    sigV4Auth: true
    sigV4Region: ap-northeast-2
    sigV4AuthType: default
```

**데이터 흐름**:
```
Prometheus(로컬, 2h) ──remoteWrite──▶ AMP(장기)
                                          ▲
                           Grafana ───────┘ (SigV4 직접 쿼리)
```

### 3. Kubecost 설치

외부 Prometheus(kube-prometheus-stack) 연동, 번들 Grafana 비활성화.

```bash
helm install kubecost oci://public.ecr.aws/kubecost/cost-analyzer \
  --namespace monitoring --version 2.4.0 \
  --set global.prometheus.enabled=false \
  --set "global.prometheus.fqdn=http://kube-prometheus-stack-prometheus.monitoring.svc.cluster.local:9090" \
  --set grafana.enabled=false \
  --set serviceAccount.name=kubecost-cost-analyzer \
  --set "serviceAccount.annotations.eks\.amazonaws\.com/role-arn=arn:aws:iam::YOUR_AWS_ACCOUNT_ID:role/pawfiler-kubecost" \
  --set persistentVolume.storageClass=gp2 \
  --set kubecostProductConfigs.clusterName=pawfiler-eks-cluster \
  --set kubecostProductConfigs.awsSpotDataRegion=ap-northeast-2
```

포트포워딩: `kubectl port-forward svc/kubecost-cost-analyzer 9090:9090 -n monitoring`

## 최종 Observability 아키텍처

```
클러스터
├── kube-prometheus-stack (Helm, ArgoCD 관리)
│   ├── Prometheus (2h retention) → remoteWrite → AMP
│   ├── node-exporter (전 노드)
│   └── kube-state-metrics
├── Loki (S3 backend, 7일 보관)
├── Fluent-bit (로그 수집 → Loki)
├── Grafana (IRSA → AMP SigV4 직접 쿼리)
│   ├── 데이터소스: Prometheus(로컬), AMP(장기), Loki
│   └── 포트포워딩: localhost:3000
└── Kubecost (비용 분석, CE/EC2 IRSA)
    └── 포트포워딩: localhost:9090
```
