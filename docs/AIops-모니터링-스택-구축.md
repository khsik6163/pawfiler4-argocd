# AIOps 모니터링 스택 구축 작업 기록

> 작성자: hansik
> 마지막 업데이트: 2026-03-19
> 관련 레포: `pawfiler4` (Terraform), `pawfiler4-argocd` (ArgoCD)

---

## 목표

클러스터 메트릭 수집 → AWS AMP 장기 저장 → Grafana 시각화 파이프라인 구축

```
Cluster Pods/Nodes
      ↓ 메트릭 수집
kube-prometheus-stack (Prometheus)
      ↓ remote_write
AWS AMP (Amazon Managed Prometheus)   ← 장기 저장
      ↑ query
Grafana (팀원 배포 / observability/grafana)

Kubecost (비용 모니터링)
      ↓ 메트릭 조회
kube-prometheus-stack (Prometheus)
```

---

## 아키텍처 결정 사항

### Helm 릴리즈 관리 방식 변경

- **기존**: Terraform `helm_release`로 kube-prometheus-stack, Grafana 관리
- **변경**: ArgoCD Application으로 이관
- **이유**: 팀원 여러 명이 동시에 `terraform apply` 시 충돌 발생 → ArgoCD로 단일화

### Kubecost 번들 Prometheus 비활성화

- **기존**: Kubecost 내장 Prometheus 사용
- **변경**: 외부 kube-prometheus-stack Prometheus 사용
- **이유**: 번들 Prometheus 이미지 pull 실패 + 중복 Prometheus 제거

### Grafana 관리 주체

- 팀원이 `infrastructure/observability/grafana/`에서 raw Deployment로 관리 중
- 우리가 만든 Helm 기반 grafana ArgoCD App은 중복이므로 제거

---

## 작업 내용

### 1. Terraform - AMP 및 IRSA 설정

**파일**: `pawfiler4/terraform/modules/helm/aiops.tf`

| 리소스                          | 설명                               |
| ------------------------------- | ---------------------------------- |
| `aws_prometheus_workspace.main` | AMP 워크스페이스 생성              |
| `aws_iam_role.prometheus_amp`   | Prometheus → AMP remote_write 권한 |
| `aws_iam_role.grafana_amp`      | Grafana → AMP query 권한           |

**IRSA (IAM Roles for Service Accounts)**: EKS 파드가 AWS 서비스에 접근할 때 IAM Role을 사용할 수 있게 해주는 방식

생성된 리소스:

- AMP Workspace ID: `ws-0f0a9920-3ba9-4e8e-98e0-d36bfc945836`
- Prometheus IRSA Role: `arn:aws:iam::YOUR_AWS_ACCOUNT_ID:role/pawfiler-prometheus-amp`
- Grafana IRSA Role: `arn:aws:iam::YOUR_AWS_ACCOUNT_ID:role/pawfiler-grafana-amp`

### 2. Terraform - Kubecost 외부 Prometheus 연결

**파일**: `pawfiler4/terraform/modules/helm/main.tf`

```hcl
resource "helm_release" "kubecost" {
  # 번들 Prometheus/Grafana 비활성화
  set { name = "prometheus.enabled",  value = "false" }
  set { name = "grafana.enabled",     value = "false" }

  # 외부 Prometheus 엔드포인트 지정
  set {
    name  = "prometheus.fqdn"
    value = "http://kube-prometheus-stack-prometheus.monitoring.svc.cluster.local:9090"
  }
}
```

> **주의**: `prometheus.fqdn` 값이 ConfigMap(`kubecost-cost-analyzer`)의 `prometheus-server-endpoint` 키에 자동 반영 안 되는 kubecost v2 버그 있음 → 아래 트러블슈팅 참고

### 3. ArgoCD - kube-prometheus-stack Application

**파일**: `pawfiler4-argocd/infrastructure/monitoring/prometheus.yaml`

ArgoCD가 Helm chart를 직접 배포하도록 Application CRD 작성:

- Chart: `kube-prometheus-stack` v61.3.2 (prometheus-community)
- Grafana 비활성화 (팀원 폴더에서 별도 관리)
- AlertManager 비활성화 (소규모)
- AMP remote_write 설정 포함
- IRSA ServiceAccount 설정 포함

### 4. ArgoCD - ApplicationSet에 monitoring 경로 추가

**파일**: `pawfiler4-argocd/applicationset.yaml`

```yaml
- path: infrastructure/monitoring # 추가
```

> **참고**: `infrastructure/monitoring`은 App of Apps 패턴. ApplicationSet이 해당 경로의 kustomize를 읽어 ArgoCD Application CRD를 클러스터에 적용함.

### 5. Grafana ArgoCD App 제거

**파일**: `pawfiler4-argocd/infrastructure/monitoring/grafana.yaml` (삭제)

팀원의 `infrastructure/observability/grafana/`와 중복 → 제거

---

## 트러블슈팅

### kubecost ConfigMap prometheus URL 미반영 문제

**증상**: helm values에 `prometheus.fqdn` 설정했지만 kubecost가 여전히 `http://kubecost-prometheus-server.monitoring`으로 요청

**원인**: kubecost v2에서 `prometheus.fqdn` 값이 ConfigMap `kubecost-cost-analyzer`의 `prometheus-server-endpoint` 키에 자동 반영되지 않는 이슈

**해결**:

```bash
# ConfigMap 직접 패치
kubectl patch configmap kubecost-cost-analyzer -n monitoring \
  --type merge \
  -p '{"data":{"prometheus-server-endpoint":"http://kube-prometheus-stack-prometheus.monitoring.svc.cluster.local:9090"}}'

# 파드 재시작
kubectl rollout restart deployment kubecost-cost-analyzer -n monitoring
```

> **TODO**: helm upgrade 시 다시 덮어씌워질 수 있음. 근본 해결은 kubecost helm values에서 올바른 키 이름 확인 필요.

### kube-prometheus-stack ArgoCD App of Apps 미반영 문제

**증상**: applicationset에 `infrastructure/monitoring` 추가했지만 `pawfiler-infra-monitoring` Application이 ArgoCD에 안 생김

**원인**: ApplicationSet destination이 `namespace: pawfiler`인데, `infrastructure/monitoring` 안의 ArgoCD Application CRD는 `namespace: argocd`에 배포되어야 함 → namespace 불일치

**해결**: `kubectl apply -f infrastructure/monitoring/prometheus.yaml` 직접 적용으로 부트스트랩

> **TODO**: App of Apps 패턴을 올바르게 구성하려면 ApplicationSet destination namespace를 `argocd`로 변경하거나 별도 ApplicationSet 분리 필요.

### DynamoDB terraform lock 해제

```bash
terraform force-unlock <lock-id>
```

### PVC immutable 에러

**증상**: kubecost apply 시 `storageClass` 변경 불가 에러

**해결**: `prometheus.server.persistentVolume.storageClass = "gp2"` 유지 (기존값과 동일하게)

---

## 현재 상태 (2026-03-19 기준)

```bash
kubectl get pods -n monitoring
```

| 파드                                          | 상태                | 비고                       |
| --------------------------------------------- | ------------------- | -------------------------- |
| prometheus-kube-prometheus-stack-prometheus-0 | ✅ Running          | AMP remote_write 중        |
| kube-prometheus-stack-operator                | ✅ Running          |                            |
| kube-prometheus-stack-kube-state-metrics      | ✅ Running          |                            |
| kubecost-cost-analyzer                        | ✅ Running          | 외부 Prometheus 연결 완료  |
| kubecost-forecasting                          | ✅ Running          |                            |
| grafana (팀원)                                | ✅ Running          | observability/grafana      |
| loki-0                                        | ❌ CrashLoopBackOff | 팀원 이슈 (우리 작업 아님) |
| fluent-bit                                    | 일부 Pending        | 노드 용량 문제             |

---

## 남은 작업

- [ ] kubecost helm values에서 prometheus ConfigMap 자동 반영되는 올바른 키 확인
- [ ] App of Apps 구조 개선 (ApplicationSet namespace 문제 해결)
- [ ] pawfiler4 `hansik2` → `main` PR 생성 (terraform 변경사항)
- [ ] Grafana 대시보드에서 kube-prometheus-stack 데이터 확인

---

## 관련 파일 구조

```
pawfiler4-argocd/
├── applicationset.yaml                          # ApplicationSet (monitoring 경로 추가)
├── infrastructure/
│   ├── monitoring/
│   │   ├── kustomization.yaml                   # prometheus.yaml만 포함
│   │   └── prometheus.yaml                      # kube-prometheus-stack ArgoCD App
│   └── observability/
│       └── grafana/                             # 팀원 Grafana (raw Deployment)

pawfiler4/terraform/modules/helm/
├── aiops.tf                                     # AMP workspace + IRSA roles
├── main.tf                                      # kubecost (외부 prometheus 설정)
└── outputs.tf                                   # AMP endpoint, role ARN outputs
```
