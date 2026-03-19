# AI 오케스트레이션 서비스 셋업 작업 기록

**날짜:** 2026-03-19  
**작업 범위:** Ray Serve 기반 딥페이크 탐지 AI 오케스트레이션 서비스 배포 완료

---

## 작업 전 상태

| 항목 | 상태 |
|---|---|
| `pawfiler-serve:latest` ECR 이미지 | ✅ 존재 (5GB, 19:17 push) |
| RayService 매니페스트 | ✅ 작성 완료 |
| Head pod | ✅ Running (t3.xlarge spot) |
| Worker pod | ❌ Pending — GPU Nodepool 없음 |
| EFS PVC `pawfiler-models-pvc` | ✅ Bound (20Gi, RWX) |
| S3 모델 파일 | ✅ 존재 (`models/` 경로) |
| EFS 모델 파일 | ❌ 미복사 |
| Head pod 상태 | ❌ CrashLoopBackOff (`click` 버전 충돌) |

---

## 수행한 작업

### 1. GPU Nodepool 추가

**파일:** `pawfiler4-argocd/infrastructure/karpenter/nodepool.yaml`

기존 `spot` NodePool에 `gpu` NodePool을 추가했다.

```yaml
apiVersion: karpenter.sh/v1
kind: NodePool
metadata:
  name: gpu
spec:
  template:
    spec:
      nodeClassRef:
        group: karpenter.k8s.aws
        kind: EC2NodeClass
        name: default
      requirements:
        - key: karpenter.sh/capacity-type
          operator: In
          values: ["spot"]
        - key: node.kubernetes.io/instance-type
          operator: In
          values: ["g5.xlarge", "g5.2xlarge"]
      taints:
        - key: nvidia.com/gpu
          value: "true"
          effect: NoSchedule
  limits:
    nvidia.com/gpu: "2"
  disruption:
    consolidationPolicy: WhenEmptyOrUnderutilized
    consolidateAfter: 30s
```

**이유:** Worker pod가 `nvidia.com/gpu` taint를 가진 노드를 필요로 하는데, 해당 NodePool이 없어서 Pending 상태였다.

---

### 2. RayService Worker nodeSelector 수정

**파일:** `pawfiler4-argocd/apps/services/ai-orchestration/rayservice.yaml`

Worker pod의 `nodeSelector`를 `karpenter.sh/capacity-type: spot` → `karpenter.sh/nodepool: gpu`로 변경했다.

```yaml
# 변경 전
nodeSelector:
  karpenter.sh/capacity-type: spot

# 변경 후
nodeSelector:
  karpenter.sh/nodepool: gpu
```

**이유:** `capacity-type: spot`만으로는 GPU 노드를 특정할 수 없고, GPU NodePool로 명시적으로 지정해야 Karpenter가 올바른 노드를 프로비저닝한다.

---

### 3. XGBoost Cascade 모델 경로 및 로딩 방식 수정

**파일:** `pawfiler4/backend/services/ai-orchestration/cascade.py`  
**파일:** `pawfiler4/backend/services/ai-orchestration/app.py`

S3에 저장된 모델 파일이 `.pkl` 형식인데 코드에서 `.json`으로 로드하려 해서 수정했다.

```python
# cascade.py — 변경 전
def __init__(self, model_path: str = "/mnt/efs/models/xgboost_cascade.json"):
    ...
    model = xgb.Booster()
    model.load_model(self.model_path)

# cascade.py — 변경 후
def __init__(self, model_path: str = "/mnt/efs/models/xgboost_cascade.pkl"):
    ...
    import pickle
    with open(self.model_path, "rb") as f:
        model = pickle.load(f)
```

```python
# app.py — 변경 전
cascade_gate = XGBoostGate.bind(model_path="/mnt/efs/models/xgboost_cascade.json")

# app.py — 변경 후
cascade_gate = XGBoostGate.bind(model_path="/mnt/efs/models/xgboost_cascade.pkl")
```

predict 메서드도 sklearn API(`predict_proba`)로 변경했다.

---

### 4. requirements.txt 생성 및 click 버전 고정

**파일:** `pawfiler4/backend/services/ai-orchestration/requirements.txt` (신규 생성)

Head pod CrashLoopBackOff 원인: `ray 2.41.0` + `click 8.3.1` 조합에서 `copy.deepcopy`가 click의 `Sentinel` 객체를 처리하지 못하는 버그.

```
ray[serve]==2.41.0
click<8.2          ← 핵심 수정
torch==2.2.0
torchvision==0.17.0
timm==0.9.12
transformers==4.36.0
xgboost==2.0.3
numpy==1.24.3
opencv-python-headless==4.8.1.78
scipy==1.15.3
boto3==1.34.34
prometheus-client==0.19.0
requests==2.32.5
```

---

### 5. Docker 이미지 재빌드 및 ECR Push

`requirements.txt`를 포함해 이미지를 재빌드하고 ECR에 push했다.

```bash
cd backend/services/ai-orchestration
docker build -t pawfiler-serve:latest .
docker tag pawfiler-serve:latest YOUR_AWS_ACCOUNT_ID.dkr.ecr.ap-northeast-2.amazonaws.com/pawfiler-serve:latest
docker push YOUR_AWS_ACCOUNT_ID.dkr.ecr.ap-northeast-2.amazonaws.com/pawfiler-serve:latest
```

ArgoCD가 새 이미지를 자동으로 감지해 Head pod를 재시작했다.

---

### 6. EFS에 모델 파일 복사

S3 `ai-preprocessing/models/`의 모델 파일 4개를 EFS `/mnt/efs/models/`에 복사했다.

```bash
kubectl run -it --rm efs-copy --image=amazon/aws-cli -n ai-orchestration --restart=Never \
  --overrides='{ ... PVC 마운트 + AWS credentials 주입 ... }' 
# aws s3 cp s3://ai-preprocessing/models/ /mnt/efs/models/ --recursive
```

**복사 결과:**
```
/mnt/efs/models/
├── video_backbone.pt    (20MB)  — 리샘플링된 최신 모델
├── xgboost_cascade.pkl  (61MB)  — 리샘플링된 최신 모델
├── mobilevit_phase2.pt  (20MB)  — Phase 2 학습 결과
└── xgboost_phase1.pkl   (61MB)  — Phase 1 학습 결과
```

---

## 작업 후 상태

| 항목 | 상태 |
|---|---|
| GPU Nodepool | ✅ 생성 완료 (g5.xlarge spot) |
| Worker pod | ⏳ Karpenter 노드 프로비저닝 대기 |
| Head pod | ✅ 새 이미지로 재시작 (click 버그 수정) |
| EFS 모델 파일 | ✅ 4개 파일 복사 완료 |
| cascade.py 모델 경로 | ✅ `.pkl` 경로로 수정 |

---

## 모니터링 명령어

```bash
# Pod 상태 확인
kubectl get pod -n ai-orchestration -w

# Karpenter 노드 프로비저닝 확인
kubectl get nodeclaims
kubectl logs -n karpenter -l app.kubernetes.io/name=karpenter --tail=30

# Head pod 로그
kubectl logs -n ai-orchestration -l role=head -f

# Ray Serve 상태
kubectl get rayservice -n ai-orchestration
```

---

## 남은 작업

1. **Worker pod Running 확인** — GPU Nodepool 반영 후 g5.xlarge 프로비저닝 대기
2. **엔드투엔드 테스트** — Cascade hit / Deep path 양쪽 경로 검증
   ```bash
   kubectl port-forward -n ai-orchestration svc/pawfiler-serve-serve-svc 8000:8000
   curl -X POST http://localhost:8000/analyze \
     -H "Content-Type: application/json" \
     -d '{"media_url": "s3://...", "modality": "video"}'
   ```
3. **video-analysis 서비스 연결** — `server.py`의 `AnalyzeVideo` 핸들러에서 Ray Serve HTTP 엔드포인트 호출
4. **`_preprocess` 구현** — `app.py`의 TODO 구간 (ffmpeg/decord 기반 실제 프레임 추출)
