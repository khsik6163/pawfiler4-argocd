# Ray Serve 기반 AI 오케스트레이션 서비스 배포

**날짜:** 2026-03-19  
**작업자:** myong  
**브랜치:** `myong/ray-serve-deployment`

## 목표

딥페이크 탐지를 위한 Ray Serve 기반 AI 오케스트레이션 서비스를 EKS에 배포하고, GPU spot 인스턴스를 활용하여 비용 최적화

## 완료된 작업

### 1. AI 오케스트레이션 서비스 구조 생성
- **경로:** `apps/services/ai-orchestration/`
- **파일:**
  - `namespace.yaml`: ai-orchestration 네임스페이스
  - `efs-pvc.yaml`: EFS 기반 모델 저장소 (static PV)
  - `rayservice.yaml`: Ray Serve 배포 설정
  - `kustomization.yaml`: Kustomize 설정

### 2. RayService 설정
**Head Pod (오케스트레이션):**
- CPU: 3 cores
- Memory: 6Gi
- 노드: t3.xlarge spot
- 역할: API 서빙, 작업 스케줄링

**GPU Worker Pod (추론):**
- CPU: 4 cores
- Memory: 16Gi
- GPU: 1x NVIDIA (g5.xlarge)
- 노드: GPU spot
- 역할: 딥페이크 탐지 모델 추론

### 3. 리소스 최적화
**문제:** Daemonset overhead (460m CPU, 816Mi memory) 때문에 노드 리소스 부족

**해결:**
- Head pod를 4 CPU → 3 CPU로 축소
- 실제 필요 리소스: 3460m CPU (3000m + 460m overhead)
- t3.xlarge (4 vCPU)로 수용 가능

### 4. Karpenter Nodepool 설정
**Spot Nodepool 업데이트:**
```yaml
values:
  - t3.medium
  - t3.large
  - t3.xlarge  # 추가
  - t3a.medium
  - t3a.large
  - m5.large
  - m5a.large
```

### 5. EFS 설정
- **FileSystem ID:** `fs-0087dd94b3d92420c`
- **PV:** `pawfiler-models-pv` (20Gi, ReadWriteMany)
- **PVC:** `pawfiler-models-pvc` (Bound)
- **Mount Path:** `/mnt/efs/models`

### 6. 문제 해결

#### 문제 1: RayCluster Pod 생성 안됨
**원인:** rayservice.yaml에 중복 포트 8080 (container ports + prometheus annotation)

**해결:** Container ports에서 8080 제거
```yaml
ports:
  - containerPort: 6379   # Ray GCS
  - containerPort: 8265   # Dashboard
  - containerPort: 8000   # Serve
  # - containerPort: 8080  # 제거
```

#### 문제 2: t3.xlarge 노드 프로비저닝 안됨
**원인:** ArgoCD가 nodepool을 관리하여 kubectl patch가 되돌려짐

**해결:** ArgoCD 소스 파일 수정
- 파일: `infrastructure/karpenter/nodepool.yaml`
- t3.xlarge 추가 후 Git push

#### 문제 3: Head Pod 리소스 부족
**원인:** 
- 초기 설정: 4 CPU + 460m overhead = 4460m
- t3.xlarge: 4000m (부족)

**해결:** Head pod를 3 CPU로 축소
- 3 CPU + 460m overhead = 3460m < 4000m ✅

## 배포 결과

### 성공
✅ Head pod가 t3.xlarge 노드에 성공적으로 배포됨
```
pawfiler-serve-raycluster-2ljp2-head-46n8b   Running
NODE: ip-10-0-103-34.ap-northeast-2.compute.internal (t3.xlarge)
```

### 미완료
⏸️ GPU Worker pod는 GPU nodepool 미생성으로 Pending 상태
```
awfiler-serve-raycluster-2ljp2-worker-gpu-workers-zclxv   Pending
```

## 비용 분석

### 예상 월 비용 (24/7 운영)
- **t3.xlarge spot (head):** $0.0624/hr × 730hr = **$45.55/월**
- **g5.xlarge spot (worker, 1-2대):** $0.2676/hr × 730hr × 1.5평균 = **$293/월**
- **총 예상 비용:** **$339/월**

### 비용 최적화 내역
| 항목 | 초기 계획 | 최종 | 절감 |
|------|----------|------|------|
| Head CPU | 4 cores | 3 cores | - |
| Head 노드 | t3.xlarge | t3.xlarge | - |
| Worker | g5.xlarge | g5.xlarge | - |
| **월 비용** | **$339** | **$339** | **$0** |

## 다음 단계

### 1. GPU Nodepool 생성
```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: gpu
spec:
  template:
    spec:
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot"]
        - key: node.kubernetes.io/instance-type
          operator: In
          values: ["g5.xlarge"]
        - key: karpenter.k8s.aws/instance-gpu-count
          operator: Gt
          values: ["0"]
```

### 2. Worker Pod에 GPU Nodepool 지정
rayservice.yaml의 workerGroupSpecs에 nodeSelector 추가:
```yaml
nodeSelector:
  karpenter.sh/nodepool: gpu
```

### 3. 모델 파일 EFS에 복사
```bash
kubectl run -it --rm efs-copy --image=amazon/aws-cli -n ai-orchestration \
  --overrides='{"spec":{"volumes":[{"name":"efs","persistentVolumeClaim":{"claimName":"pawfiler-models-pvc"}}],"containers":[{"name":"aws-cli","image":"amazon/aws-cli","command":["sh"],"volumeMounts":[{"name":"efs","mountPath":"/mnt/efs"}]}]}}'

# Pod 내부에서
aws s3 cp s3://ai-preprocessing/models/ /mnt/efs/models/ --recursive
```

### 4. Ray Serve 애플리케이션 배포
- 모델 로딩 확인
- API 엔드포인트 테스트
- 오토스케일링 동작 확인

## 참고 자료

### 생성된 파일
- `apps/services/ai-orchestration/namespace.yaml`
- `apps/services/ai-orchestration/efs-pvc.yaml`
- `apps/services/ai-orchestration/rayservice.yaml`
- `apps/services/ai-orchestration/kustomization.yaml`
- `infrastructure/karpenter/nodepool.yaml` (수정)

### 관련 커밋
- `7789386` - myong/infra: Add t3.xlarge to spot nodepool for head pod
- `326af0f` - myong/optimize: Reduce head to 3 CPU, 6Gi for t3.xlarge compatibility
- `7ea676a` - myong/fix: Remove duplicate port 8080 from RayService head container

### 기술 스택
- **Ray Serve:** 2.41.0
- **KubeRay Operator:** v1.0.0
- **Karpenter:** Spot instance provisioning
- **EFS CSI Driver:** 모델 저장소
- **ArgoCD:** GitOps 배포

## 트러블슈팅 노트

### RayCluster Controller 동작 확인
```bash
# Controller 로그 확인
kubectl logs -n kuberay-system -l app.kubernetes.io/name=kuberay-operator --tail=100

# RayCluster 상태 확인
kubectl get raycluster -n ai-orchestration
kubectl describe raycluster <name> -n ai-orchestration
```

### Karpenter 노드 프로비저닝 확인
```bash
# Karpenter 로그
kubectl logs -n karpenter -l app.kubernetes.io/name=karpenter --tail=50

# NodeClaim 상태
kubectl get nodeclaims

# Nodepool 설정 확인
kubectl get nodepool spot -o yaml
```

### EFS 마운트 확인
```bash
# PVC 상태
kubectl get pvc -n ai-orchestration

# Pod에서 EFS 마운트 테스트
kubectl exec -it <pod-name> -n ai-orchestration -- ls -la /mnt/efs/models
```

## 결론

Ray Serve 기반 AI 오케스트레이션 서비스의 Head pod 배포에 성공했습니다. Daemonset overhead를 고려한 리소스 최적화와 Karpenter를 통한 spot 인스턴스 활용으로 비용 효율적인 구조를 구축했습니다. GPU worker 배포를 위한 GPU nodepool 생성이 다음 단계로 남아있습니다.
