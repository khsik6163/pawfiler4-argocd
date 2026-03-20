# EKS 클러스터 최적화 트러블슈팅

## 성과 요약

| 항목 | 개선 전 | 개선 후 |
|------|--------|--------|
| 노드 수 | 7개 | 5개 (온디맨드 2 + Karpenter spot 3) |
| Cluster Autoscaler | IAM Role 고아 리소스 존재 | 완전 제거 |
| node-group-spot | Karpenter와 중복 운영 | 제거, Karpenter 단일 관리 |
| nvidia-device-plugin | 전체 노드 6개에 배포 | GPU 노드 1개로 한정 |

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
