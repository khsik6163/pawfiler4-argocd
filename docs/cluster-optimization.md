# EKS 클러스터 최적화 트러블슈팅

> **문서 작성 원칙**: 이 문서는 반드시 **성과 중심**으로 작성한다.
> 트러블슈팅 내용을 추가할 때는 항상 상단 "성과 요약" 테이블을 먼저 업데이트할 것.
> Before / After / 효과(수치) 세 컬럼을 모두 채워야 한다.

## 성과 요약

| 항목 | Before | After | 효과 |
|------|--------|-------|------|
| 노드 수 | 7개 | 5개 | **노드 2개 제거, 비용 절감** |
| Cluster Autoscaler IAM | 고아 리소스 잔존 | 완전 제거 | 불필요한 AWS 리소스 정리 |
| node-group-spot | Karpenter와 중복 운영 | 제거, Karpenter 단일 관리 | 오토스케일러 이중화 제거 |
| nvidia-device-plugin | 전체 노드 6개에 배포 | GPU 노드 1개로 한정 | 파드 슬롯 낭비 제거 |
| honeybeepf 메모리 | request 512Mi (실사용 13~28Mi) | request 128Mi | **노드당 384Mi 회수** |
| admin DB 크리덴셜 | 평문 패스워드 하드코딩 | ExternalSecret 참조 | 보안 취약점 제거 |
| pawfiler-base | Degraded (ClusterSecretStore not found) | Synced/Healthy | ExternalSecret 정상화 |

---

## 1. Cluster Autoscaler IAM 고아 리소스 제거

**증상**

Karpenter 전환 이후 Cluster Autoscaler Helm release는 주석처리됐으나, IAM Role/Policy(`pawfiler-cluster-autoscaler`)가 AWS에 남아있었다. 테라폼 코드에도 리소스 블록이 유지된 상태였다.

**원인**

Helm release 주석처리 시 IAM 리소스를 함께 정리하지 않았다.

**해결**

```bash
terraform destroy \
  -target="module.helm.aws_iam_role_policy.cluster_autoscaler" \
  -target="module.helm.aws_iam_role.cluster_autoscaler" \
  -refresh=false
```

테라폼 코드 및 outputs.tf에서 관련 블록 제거.

---

## 2. node-group-spot / Karpenter 중복 운영

**증상**

클러스터에 노드가 7개로 과잉 운영되고 있었다. 확인 결과 spot 노드가 4개였다.

```
node-group-spot (managed)  : 2개 (t3.medium)
Karpenter spot NodePool    : 2개 (t3.medium, t3a.large)
node-group-ondemand        : 2개
node-group-gpu             : 1개
```

**원인**

Karpenter 도입 시 `node-group-spot`의 `desired_size`를 0으로 설정했으나, 테라폼에 `ignore_changes = [scaling_config[0].desired_size]`가 설정돼 있어 실제 클러스터에 반영되지 않았다. Karpenter spot NodePool과 managed node group spot이 동시에 운영됐다.

**해결**

AWS CLI로 managed node group 직접 삭제 후 테라폼 state 및 코드에서 제거:

```bash
aws eks delete-nodegroup \
  --cluster-name pawfiler-eks-cluster \
  --nodegroup-name pawfiler-node-group-spot \
  --region ap-northeast-2

terraform state rm "module.eks.aws_eks_node_group.spot"
```

Karpenter가 자동으로 새 spot 노드를 프로비저닝하며 파드 재스케줄링 완료.

---

## 3. nvidia-device-plugin 전체 노드 배포

**증상**

`nvidia-device-plugin-daemonset`이 GPU가 없는 노드 포함 전체 6개 노드에 배포돼 파드 슬롯을 낭비하고 있었다. 일부 DaemonSet 파드(fluent-bit, node-exporter, otel-collector)가 "Too many pods" 오류로 Pending 상태였다.

**원인**

`nvidia-device-plugin` 배포 시 `nodeSelector`가 설정되지 않아 모든 노드에 스케줄링됐다.

**해결**

```bash
kubectl patch daemonset nvidia-device-plugin-daemonset -n kube-system \
  -p '{"spec":{"template":{"spec":{"nodeSelector":{"karpenter.sh/nodepool":"gpu"}}}}}'
```

GPU NodePool 노드 1개에만 배포되도록 제한. 노드 7개 → 5개로 감소, Karpenter consolidation 정상 작동.

---

## 현재 클러스터 구성

| 노드 | 타입 | 관리 주체 | 용도 |
|------|------|---------|------|
| node-group-ondemand x2 | t3.medium ON_DEMAND | Managed Node Group | 안정적인 시스템 파드 |
| Karpenter spot x3 | t3.medium/t3a.large/t3a.medium | Karpenter | 일반 워크로드 |
| node-group-gpu x1 | g5.xlarge SPOT | Managed Node Group | AI/GPU 워크로드 |

> node-group-gpu는 팀원이 AI 서비스용으로 수동 생성. 테라폼 코드 추가 예정.

---

## 4. honeybeepf DaemonSet 리소스 과다 할당

**증상**

`honeybeepf` DaemonSet의 메모리 request가 512Mi로 설정돼 있었으나 실제 사용량은 13~28Mi였다. 노드당 500Mi 가까이 낭비되고 있었다.

**원인**

초기 배포 시 보수적으로 리소스를 잡았으나 실사용량 기반으로 조정하지 않았다.

**해결**

```bash
kubectl patch daemonset honeybeepf -n honeybeepf \
  -p '{"spec":{"template":{"spec":{"containers":[{"name":"honeybeepf","resources":{"requests":{"memory":"128Mi","cpu":"100m"},"limits":{"memory":"256Mi","cpu":"500m"}}}]}}}}'
```

| 항목 | 변경 전 | 변경 후 |
|------|--------|--------|
| memory request | 512Mi | 128Mi |
| memory limit | 1Gi | 256Mi |

> ⚠️ honeybeepf는 ArgoCD 관리 밖, Git 코드 없음. 재배포 시 원복될 수 있음.

---

## 5. pawfiler-base Degraded (ClusterSecretStore not found)

**증상**

`pawfiler-base` ArgoCD 앱이 Degraded 상태. `db-credentials-external` ExternalSecret이 `SecretSyncedError` 상태였다.

```
could not get ClusterSecretStore "aws-parameter-store",
ClusterSecretStore.external-secrets.io "aws-parameter-store" not found
```

**원인**

`cluster-secret-store.yaml`이 ArgoCD 관리 밖이라 클러스터에 적용되지 않은 상태였다. 부트스트랩 특성상 ArgoCD가 자기 자신의 레포 접근 Secret을 만들기 전에 ClusterSecretStore가 필요하므로 수동 apply가 필요한 구조다.

**해결**

```bash
kubectl apply -f infrastructure/cluster-secret-store.yaml

# ExternalSecret 강제 재sync
kubectl annotate externalsecret db-credentials-external -n pawfiler force-sync="$(date +%s)" --overwrite
kubectl annotate externalsecret auth-credentials-external -n pawfiler force-sync="$(date +%s)" --overwrite
```

→ 두 ExternalSecret 모두 `SecretSynced / Ready: True` 확인
→ `pawfiler-base`, `pawfiler-auth` 모두 Synced/Healthy 복구

**구조적 한계**

`cluster-secret-store.yaml`, `argocd-repo-external-secret.yaml`, `applicationset.yaml` 세 파일은 ArgoCD 부트스트랩 특성상 수동 apply가 불가피하다. 클러스터 재구성 시 반드시 이 순서로 적용해야 한다:

```
1. kubectl apply -f cluster-secret-store.yaml
2. kubectl apply -f argocd-repo-external-secret.yaml
3. kubectl apply -f applicationset.yaml
```
