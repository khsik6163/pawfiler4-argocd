# RayService 배포 트러블슈팅 기록

**날짜:** 2026-03-20  
**결과:** Head + Worker 모두 1/1 Running 성공

---

## 문제 1: GPU NodePool SCP 차단

**증상:** Karpenter가 g5.xlarge 노드를 계속 프로비저닝 실패

```
UnauthorizedOperation: ec2:RunInstances
explicit deny in service control policy: arn:aws:organizations::609318412414:policy/p-jr23q446
```

**원인:** AWS Organizations SCP가 `pawfiler-karpenter-controller` role의 `ec2:RunInstances`를 명시적 deny. Karpenter IAM 권한과 무관하게 상위 조직 정책에서 차단.

**해결:** Karpenter 우회하고 EKS managed node group으로 직접 생성.

```bash
aws eks create-nodegroup \
  --cluster-name pawfiler-eks-cluster \
  --nodegroup-name pawfiler-node-group-gpu \
  --node-role arn:aws:iam::YOUR_AWS_ACCOUNT_ID:role/pawfiler-eks-node-group-role \
  --subnets subnet-0dbec778d8a32bd57 subnet-024efc2ffafa1cd48 \
  --instance-types g5.xlarge \
  --capacity-type SPOT \
  --ami-type AL2_x86_64_GPU \
  --scaling-config minSize=0,maxSize=2,desiredSize=1 \
  --disk-size 50 \
  --taints key=nvidia.com/gpu,value=true,effect=NO_SCHEDULE \
  --region ap-northeast-2
```

> ⚠️ `--disk-size`는 create 시에만 설정 가능. 나중에 변경하려면 노드그룹 재생성 필요.

---

## 문제 2: nvidia device plugin 미설치

**증상:** GPU 노드가 Ready인데 Worker pod가 `Insufficient nvidia.com/gpu`로 Pending

**원인:** AL2_x86_64_GPU AMI는 GPU 드라이버만 포함. k8s가 GPU를 resource로 인식하려면 nvidia device plugin daemonset 별도 설치 필요.

**해결:**

```bash
kubectl apply -f https://raw.githubusercontent.com/NVIDIA/k8s-device-plugin/v0.17.0/deployments/static/nvidia-device-plugin.yml
```

설치 후 노드 Allocatable에 `nvidia.com/gpu: 1` 확인.

---

## 문제 3: nodeSelector 라벨 불일치

**증상:** Worker pod nodeSelector `karpenter.sh/nodepool: gpu`인데 managed node group 노드에 해당 라벨 없음

**원인:** Karpenter가 프로비저닝한 노드가 아니라 managed node group 노드라 Karpenter 라벨이 자동으로 안 붙음.

**해결:** 수동으로 라벨 추가.

```bash
kubectl label node <gpu-node-name> karpenter.sh/nodepool=gpu
```

---

## 문제 4: 디스크 부족으로 이미지 pull 실패

**증상:** Worker pod `Evicted` — `no space left on device`

```
The node was low on resource: ephemeral-storage.
write .../libtriton.so: no space left on device
```

**원인:** g5.xlarge 기본 디스크 20GB. 5GB 이미지 압축 해제 시 공간 부족.

**해결:** 노드그룹 재생성 시 `--disk-size 50` 지정.

---

## 문제 5: Worker pod resource request가 g5.xlarge 용량 초과

**증상:** Worker pod `Insufficient cpu, Insufficient memory`

**원인:** Worker requests `cpu: 4, memory: 16Gi`인데 g5.xlarge(4vCPU/16GB)는 시스템 예약분 빼면 부족.

**해결:** `rayservice.yaml` worker resource 축소.

```yaml
resources:
  requests:
    cpu: "3"
    memory: "12Gi"
    nvidia.com/gpu: "1"
  limits:
    cpu: "3800m"
    memory: "14Gi"
    nvidia.com/gpu: "1"
```

---

## 문제 6: ArgoCD가 로컬 변경을 계속 덮어씀

**증상:** `kubectl apply` / `kubectl patch` 해도 pod 재생성 시 구버전 spec으로 돌아옴

**원인:** ArgoCD auto-sync가 git repo 기준으로 계속 reconcile. 로컬 변경은 의미 없음.

**해결:** git push 후 ArgoCD 강제 refresh.

```bash
git add . && git commit -m "fix: ..." && git push
kubectl annotate application pawfiler-ai-orchestration -n argocd argocd.argoproj.io/refresh=hard --overwrite
```

---

## 문제 7: Head pod CrashLoopBackOff — probe 닭-달걀 문제

**증상:** Head pod가 계속 재시작. `Exit Code: 1`. Serve 앱이 배포 안 됨.

**원인:** 구조적 순환 의존성:
1. KubeRay는 head가 Ready여야 Serve 앱 배포
2. head Ready는 readiness probe(`8000/-/healthz`) 통과 필요
3. `8000/-/healthz`는 Serve 앱이 떠야 응답
4. → Serve 앱이 영원히 배포 안 됨

**해결:** head readiness/liveness probe를 Serve와 무관한 Ray Dashboard 포트로 변경.

```yaml
readinessProbe:
  httpGet:
    path: /
    port: 8265  # Ray Dashboard — Serve 없이도 응답
  initialDelaySeconds: 60
  periodSeconds: 15
  failureThreshold: 10
livenessProbe:
  httpGet:
    path: /
    port: 8265
  initialDelaySeconds: 60
  periodSeconds: 30
  failureThreshold: 10
```

---

## 최종 상태

```
NAME                                                      READY   STATUS    RESTARTS   AGE
awfiler-serve-raycluster-xxx-worker-gpu-workers-xxx       1/1     Running   0          -
pawfiler-serve-raycluster-xxx-head-xxx                    1/1     Running   0          -
```

## 재배포 절차 (다음에 올릴 때)

```bash
# 1. 노드그룹 올리기
aws eks update-nodegroup-config --cluster-name pawfiler-eks-cluster \
  --nodegroup-name pawfiler-node-group-gpu \
  --scaling-config minSize=0,maxSize=2,desiredSize=1 --region ap-northeast-2

# 2. ACTIVE 확인 후 라벨 + device plugin
kubectl label node <gpu-node> karpenter.sh/nodepool=gpu
kubectl apply -f https://raw.githubusercontent.com/NVIDIA/k8s-device-plugin/v0.17.0/deployments/static/nvidia-device-plugin.yml

# 3. RayService 배포
kubectl replace --force -f apps/services/ai-orchestration/rayservice.yaml
```

---

## 문제 8: PV/PVC namespace 꼬임 반복

**증상:** PV가 `ai-orchestration/pawfiler-models-pvc`에 계속 바인딩됨. `pawfiler` namespace PVC는 Pending 유지.

**원인:**
- `kustomization.yaml`에 `namespace: ai-orchestration` 고정돼 있어서 ArgoCD가 모든 리소스를 `ai-orchestration`에 배포
- RayService yaml은 `namespace: pawfiler`인데 kustomize가 덮어씀
- `ai-orchestration` PVC가 Terminating 상태로 PV를 계속 점유

**해결:**
1. `ai-orchestration` PVC finalizer 제거
```bash
kubectl patch pvc pawfiler-models-pvc -n ai-orchestration -p '{"metadata":{"finalizers":null}}'
```
2. PV claimRef 초기화
```bash
kubectl patch pv pawfiler-models-pv -p '{"spec":{"claimRef":{"namespace":"pawfiler","name":"pawfiler-models-pvc","uid":null,"resourceVersion":null}}}'
```
3. `kustomization.yaml`에서 `namespace: ai-orchestration` 제거
4. `pv-pvc.yaml` 파일로 PV/PVC 명시적 관리

**재발 방지:** `pv-pvc.yaml`을 git에 등록해 ArgoCD가 항상 올바른 상태로 유지.

---

## 문제 9: Ray 클러스터 CPU 부족 (orchestrator/metrics_collector UPDATING)

**증상:** 대부분 deployment HEALTHY인데 orchestrator, metrics_collector만 계속 UPDATING

**원인:** head(3 CPU) + worker(4 CPU) = 7 CPU 전부 소진. orchestrator(1 CPU), metrics_collector(0.5 CPU) replica 스케줄 불가.

**해결:** `serveConfigV2`에서 orchestrator에 `ray_actor_options.num_cpus: 0.5` 추가.

---

## 재배포 시 주의사항

```bash
# PV/PVC는 yaml로 관리 — 절대 수동 삭제 금지
kubectl apply -f apps/services/ai-orchestration/pv-pvc.yaml

# PVC Terminating 걸리면
kubectl patch pvc pawfiler-models-pvc -n <namespace> -p '{"metadata":{"finalizers":null}}'

# PV Released 상태면 claimRef 초기화
kubectl patch pv pawfiler-models-pv -p '{"spec":{"claimRef":{"namespace":"pawfiler","name":"pawfiler-models-pvc","uid":null,"resourceVersion":null}}}'
```
