# Observability 스택 구축 및 트러블슈팅

## 개요

파드 로그 모니터링을 위해 **Fluent-bit → Loki → Grafana** 스택을 구성했다.
단순 구성에서 끝나지 않고 실제 로그를 확인하는 과정에서 여러 문제를 발견하고 개선했다.

**스택 구성**
- Fluent-bit: 각 노드의 파드 로그 수집 (DaemonSet)
- Loki: 로그 저장 및 쿼리 (S3 백엔드)
- Grafana: 로그 시각화 및 쿼리 UI

---

## 트러블슈팅

### 1. Loki CrashLoopBackOff - PVC 권한 오류

**증상**
```
loki-0   0/1   CrashLoopBackOff   51 (2m18s ago)   3h58m
```

**원인 분석**

![loki permission denied 에러](./images/loki-permission-denied.png)

```
mkdir /loki/index_cache: permission denied
```
StatefulSet에 `securityContext` 설정이 없어서 PVC 볼륨이 root 소유로 생성됐고,
Loki 컨테이너(UID 10001)가 쓰기 권한을 얻지 못했다.

**시도 1 - securityContext 추가**
```yaml
securityContext:
  fsGroup: 10001
  runAsUser: 10001
  runAsNonRoot: true
```
→ 기존 PVC가 이미 root 권한으로 생성되어 있어서 해결 안 됨. PVC 삭제 후 재생성해도 동일.

**시도 2 - initContainer로 권한 강제 변경 (해결)**
```yaml
initContainers:
- name: fix-permissions
  image: busybox
  command: ["sh", "-c", "chown -R 10001:10001 /loki"]
  volumeMounts:
  - name: storage
    mountPath: /loki
  securityContext:
    runAsUser: 0
```
파드 시작 전 root로 볼륨 소유권을 변경해서 해결.

---

### 2. Loki S3 버킷 설정 오류

**증상**
```
InvalidParameter: minimum field size of 1, GetObjectInput.Bucket
```

**원인 분석**

Loki 3.0에서 S3 설정 형식이 변경됐다.
기존 단일 URL 방식은 버킷명을 파싱하지 못해 빈 값으로 전달됨.

```yaml
# 잘못된 형식 (버킷명 파싱 실패)
aws:
  s3: s3://pawfiler-loki-chunks
  region: ap-northeast-2
```

**해결**
```yaml
# 수정된 형식 (bucketnames 필드 분리)
aws:
  bucketnames: pawfiler-loki-chunks
  region: ap-northeast-2
```

---

### 3. Grafana 패스워드 평문 노출

**증상**
```yaml
env:
- name: GF_SECURITY_ADMIN_PASSWORD
  value: "admin"
```
패스워드가 Git에 평문으로 커밋되어 있었다.

**원인 분석**

프라이빗 레포라도 아래 리스크가 있다.
- 팀원 전체에게 패스워드 노출
- Git history에 영구적으로 기록
- 레포가 실수로 public 전환 시 즉시 노출

**해결**

Kubernetes Secret으로 분리:
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: grafana-secret
  namespace: monitoring
type: Opaque
stringData:
  admin-password: "changeme"
---
env:
- name: GF_SECURITY_ADMIN_PASSWORD
  valueFrom:
    secretKeyRef:
      name: grafana-secret
      key: admin-password
```

> 추후 개선: AWS Secrets Manager + External Secrets Operator 연동

---

### 4. 불필요한 시스템 로그 수집으로 인한 S3 비용 낭비

**증상**

Fluent-bit이 클러스터 전체 로그를 수집하고 있었다.

**원인 분석**

실제 클러스터 파드 분포:

| 네임스페이스 | 파드 수 | 비고 |
|-------------|--------|------|
| kube-system | ~30개 | aws-node, ebs-csi, kube-proxy 등 |
| monitoring | ~20개 | fluent-bit, prometheus, grafana 등 |
| argocd | 7개 | ArgoCD 컴포넌트 |
| external-secrets-system | 6개 | - |
| honeybeepf | 6개 | - |
| karpenter | 2개 | - |
| kuberay-system | 1개 | - |
| **pawfiler** | **11개** | **실제 서비스 파드** |
| 합계 | ~100개 | - |

전체 로그의 약 **89%가 서비스와 무관한 시스템 로그**였다.

**해결**

Fluent-bit에 네임스페이스 필터 추가:
```ini
[FILTER]
    Name    grep
    Match   kube.*
    Regex   $kubernetes['namespace_name'] pawfiler
```
→ 로그 수집량 약 89% 감소

---

### 5. health check 로그 필터링 미작동

**증상**

필터 적용 후에도 Grafana에서 health check 로그가 계속 수집됨:
```
INFO: 10.0.3.55:30974 - "GET /health HTTP/1.1" 200 OK
```

**원인 분석**

`Merge_Log On` 설정으로 인해 컨테이너 로그가 JSON으로 파싱되면서 `log` 필드 내용이 최상위 필드로 분해된다. 이 과정에서 `Exclude log` 패턴이 적용되는 시점에는 `log` 필드가 이미 사라진 상태라 패턴 매칭이 동작하지 않았다.

추가로 fluent-bit 로그에서 버퍼 크기 부족 경고도 발견됨:
```
[warn] cannot increase buffer: current=32000 requested=64768 max=32000
```

**시도 1 - 정규식 패턴 변경**
```ini
Exclude log .*HTTP/1.1\" 200.*
Exclude log .*GET /health.*
```
→ 이스케이프 문제 및 Merge_Log 파싱 순서 문제로 여전히 미작동.

**시도 2 - 단순 문자열 매칭으로 변경 (진행 중)**
```ini
Exclude log /health
Exclude log /ready
Exclude log /ping
```
패턴을 단순화하고 버퍼 크기도 함께 증가:
```ini
Buffer_Chunk_Size 64KB
Buffer_Max_Size   128KB
```

---

### 6. ArgoCD application-controller CPU 과부하

**증상**
```
argocd-application-controller-0   1274m   541Mi
```
CPU 1274m으로 노드 전체 CPU의 68%를 점유. 클러스터 전반 성능 저하.

**원인 분석**

두 가지 원인이 복합적으로 작용했다.

1. **폴링 주기 과도하게 단축**: `timeout.reconciliation`을 180s → 30s로 변경하면서 19개 앱을 6배 빠르게 reconcile
2. **external-secrets-operator sync 반복 실패**: CRD `metadata.annotations` 크기가 262144 bytes(256KB) 한도 초과로 client-side apply 실패, ArgoCD가 계속 재시도

```
Failed sync attempt to 2.1.0: CustomResourceDefinition "clustersecretstores.external-secrets.io"
is invalid: metadata.annotations: Too long: must have at most 262144 bytes
```

**해결**

1. 폴링 주기 복구:
```bash
kubectl patch configmap argocd-cm -n argocd --type merge ...
kubectl rollout restart statefulset argocd-application-controller -n argocd
```

2. external-secrets-operator에 Server-side apply 적용:
```yaml
syncOptions:
  - CreateNamespace=true
  - ServerSideApply=true  # 추가
```

**Client-side apply vs Server-side apply**

기존 `kubectl apply`(client-side)는 변경사항을 계산하기 위해 이전 상태 전체를 `kubectl.kubernetes.io/last-applied-configuration` annotation에 통째로 저장한다. CRD처럼 스펙이 큰 리소스는 이 annotation 자체가 256KB를 초과해서 저장에 실패한다.

```json
// client-side apply: metadata annotation에 CRD 전체 내용을 저장
{
  "annotations": {
    "kubectl.kubernetes.io/last-applied-configuration": "{\"apiVersion\":\"apiextensions.k8s.io/v1\",\"kind\":\"CustomResourceDefinition\",\"metadata\":{\"name\":\"clustersecretstores.external-secrets.io\"},\"spec\":{\"group\":\"external-secrets.io\",\"names\":{\"kind\":\"ClusterSecretStore\",\"plural\":\"clustersecretstores\"},\"scope\":\"Cluster\",\"versions\":[{\"name\":\"v1\",\"schema\":{\"openAPIV3Schema\":{\"properties\":{\"spec\":{\"properties\":{\"provider\":{\"properties\":{\"aws\":{...},\"vault\":{...},\"gcpsm\":{...}}}}}}}}},{\"name\":\"v1beta1\",...}]}}"
    // 실제로는 aws, vault, gcp 등 수십 개 프로바이더 스펙이 전부 포함되어 300KB+ 분량
  }
}
```

Server-side apply는 변경사항 계산을 쿠버네티스 서버가 직접 처리한다. annotation에 전체 내용을 저장하는 대신 "어떤 필드를 누가 소유하는지"만 추적하기 때문에 크기 제한에 걸리지 않는다.

```json
// server-side apply: 필드 소유권만 추적
{
  "managedFields": [
    {
      "manager": "argocd",
      "fields": ["spec.versions", "spec.names", "spec.scope", "spec.group", ...]
    }
  ]
}
```

---

## 향후 개선 사항

### 구조화 로깅 (slog 도입)

현재 모든 Go 서비스가 표준 `log` 패키지를 사용해 평문 로그를 출력한다.
```
2026/03/20 06:46:51 Loaded 27 questions from database into memory
```
`log/slog`로 교체하면 JSON 구조화 로그가 출력되어 Grafana에서 레벨별 필터링이 가능해진다.
```json
{"time":"2026-03-20T06:46:51Z","level":"INFO","msg":"Loaded 27 questions","count":27}
```
- community 서비스부터 우선 적용 예정
- 팀 전체 적용은 별도 브랜치 PR로 진행

### 로그 레벨별 Retention 전략

| 레벨 | 보관 기간 | 비고 |
|------|----------|------|
| ERROR | 30일 | 장애 원인 분석 |
| WARN | 14일 | 이상 징후 추적 |
| INFO | 7일 | 디버깅용 |
| 결제/보안 | 5년 | 전자금융거래법 의무 (실서비스 기준) |

현재는 단일 retention 3일 적용 중 (7일 → 3일로 단축, S3 비용 절감). 구조화 로깅 도입 후 레벨별 분리 예정.

### OpenTelemetry 도입 검토

현재 구조에서는 서비스 간 요청 흐름 추적이 불가능하다.
OTel 도입 시 분산 트레이싱으로 병목 지점을 특정할 수 있으나,
전 서비스 SDK 적용 및 collector 배포가 필요해 팀 전체 합의 후 진행 예정.
