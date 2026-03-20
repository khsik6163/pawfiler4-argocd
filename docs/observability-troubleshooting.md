# Observability 스택 구축 및 트러블슈팅

## 성과 요약

| 항목 | 내용 |
|------|------|
| 로그 수집량 | 전체 대비 **89% 감소** (시스템 로그 제거, 서비스 로그만 수집) |
| S3 비용 | Loki retention 7일 → 3일로 단축, **약 50% 절감** |
| 보안 | Grafana 패스워드 평문 → Kubernetes Secret 분리 |
| 안정성 | Loki PVC 권한 오류, S3 설정 오류, ArgoCD CRD sync 실패 해결 |
| 가시성 | Fluent-bit → Loki → Grafana 파이프라인 구축, 서비스 로그 실시간 조회 |

---

## 스택 구성

```
파드 로그 → Fluent-bit (DaemonSet) → Loki (S3 백엔드) → Grafana
```

| 컴포넌트 | 역할 | 선택 이유 |
|---------|------|---------|
| Fluent-bit | 각 노드에서 파드 로그 수집 | 경량 (파드당 5~7Mi), 풍부한 필터 기능 |
| Loki | 로그 저장 및 쿼리 | S3 백엔드로 저렴, Grafana 네이티브 연동 |
| Grafana | 로그 시각화 및 쿼리 UI | Loki/Prometheus 통합 대시보드 |

**설계 원칙**: 수집 범위를 서비스 네임스페이스(pawfiler)로 한정해 비용과 노이즈를 최소화.

---

## 트러블슈팅

### 1. Loki CrashLoopBackOff - PVC 권한 오류

**증상**
```
loki-0   0/1   CrashLoopBackOff   51 (2m18s ago)   3h58m
```

**원인**

![loki permission denied 에러](./image/loki-permission-denied.png)

```
mkdir /loki/index_cache: permission denied
```

StatefulSet에 `securityContext` 설정이 없어서 PVC 볼륨이 root 소유로 생성됐고, Loki 컨테이너(UID 10001)가 쓰기 권한을 얻지 못했다.

**시도 1 - securityContext 추가 → 실패**
```yaml
securityContext:
  fsGroup: 10001
  runAsUser: 10001
```
기존 PVC가 이미 root 권한으로 생성되어 있어서 해결 안 됨.

**시도 2 - initContainer로 권한 강제 변경 → 해결**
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

**원인**

Loki 3.0에서 S3 설정 형식이 변경됐다. 기존 단일 URL 방식은 버킷명을 파싱하지 못해 빈 값으로 전달됨.

**해결**
```yaml
# 잘못된 형식
aws:
  s3: s3://pawfiler-loki-chunks

# 수정된 형식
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
  value: "admin"   # Git에 평문으로 커밋
```

**원인**

프라이빗 레포라도 팀원 전체 노출, Git history 영구 기록, 실수로 public 전환 시 즉시 노출 리스크가 있다.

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

### 4. 불필요한 시스템 로그 수집 - S3 비용 낭비

**증상**

Fluent-bit이 클러스터 전체 로그를 수집하고 있었다.

**원인**

실제 클러스터 파드 분포:

| 네임스페이스 | 파드 수 | 비고 |
|-------------|--------|------|
| kube-system | ~30개 | aws-node, ebs-csi, kube-proxy 등 |
| monitoring | ~20개 | fluent-bit, prometheus, grafana 등 |
| argocd | 7개 | ArgoCD 컴포넌트 |
| external-secrets-system | 6개 | - |
| honeybeepf | 6개 | eBPF 에이전트 |
| karpenter | 2개 | - |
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
→ 로그 수집량 약 89% 감소, S3 비용 대폭 절감

---

### 5. health check 로그 필터링 미작동

**증상**

필터 적용 후에도 Grafana에서 health check 로그가 계속 수집됨:
```
INFO: 10.0.3.55:30974 - "GET /health HTTP/1.1" 200 OK
```

**원인**

`Merge_Log On` 설정으로 컨테이너 로그가 JSON으로 파싱되면서 `log` 필드가 최상위로 분해된다. `Exclude log` 패턴이 적용되는 시점에는 `log` 필드가 이미 사라진 상태라 매칭이 동작하지 않았다.

추가로 버퍼 크기 부족 경고도 발견:
```
[warn] cannot increase buffer: current=32000 requested=64768 max=32000
```

**시도 1 - 정규식 패턴 변경 → 실패**
```ini
Exclude log .*HTTP/1.1\" 200.*
```
이스케이프 문제 및 Merge_Log 파싱 순서 문제로 미작동.

**시도 2 - 단순 문자열 매칭 + 버퍼 증가 → 적용 중**
```ini
Exclude log /health
Exclude log /ready
Exclude log /ping

Buffer_Chunk_Size 64KB
Buffer_Max_Size   128KB
```

---

### 6. ArgoCD application-controller CPU 과부하

**증상**
```
argocd-application-controller-0   1274m   541Mi
```
CPU 1274m으로 노드 전체 CPU의 68% 점유.

**원인**

external-secrets-operator CRD의 `metadata.annotations` 크기가 256KB 한도를 초과해 client-side apply가 반복 실패하면서 ArgoCD가 계속 재시도했다.

```
Failed sync attempt to 2.1.0: CustomResourceDefinition "clustersecretstores.external-secrets.io"
is invalid: metadata.annotations: Too long: must have at most 262144 bytes
```

**배경: Client-side apply vs Server-side apply**

기존 `kubectl apply`(client-side)는 이전 상태 전체를 `last-applied-configuration` annotation에 저장한다. CRD처럼 스펙이 큰 리소스는 이 annotation이 256KB를 초과해 실패한다.

```json
// client-side: annotation에 CRD 전체 저장 (300KB+)
{
  "annotations": {
    "kubectl.kubernetes.io/last-applied-configuration": "{\"spec\":{\"versions\":[{\"name\":\"v1\",\"schema\":{\"openAPIV3Schema\":{\"properties\":{\"spec\":{\"properties\":{\"provider\":{\"properties\":{\"aws\":{...},\"vault\":{...},\"gcpsm\":{...}}}}}}}}}}]}}"
  }
}

// server-side: 필드 소유권만 추적 (경량)
{
  "managedFields": [
    {
      "manager": "argocd",
      "fields": ["spec.versions", "spec.names", "spec.scope", ...]
    }
  ]
}
```

**해결**

external-secrets-operator ArgoCD 앱에 `ServerSideApply=true` 추가:
```yaml
syncOptions:
  - CreateNamespace=true
  - ServerSideApply=true
```

---

### 7. ArgoCD external-secrets-operator OutOfSync - ignoreDifferences 적용

**증상**
```
external-secrets-operator   OutOfSync   Healthy
argocd-application-controller-0   1274m   (정상 200~400m)
```

**원인**

external-secrets Helm chart가 배포될 때 `cert-controller`가 런타임에 `ValidatingWebhookConfiguration`의 `caBundle` 필드에 TLS 인증서를 자동 주입한다. ArgoCD는 Git 정의에 없는 이 필드를 diff로 감지해 계속 OutOfSync로 표시하고 재시도한다.

```
# Git 정의 (caBundle 없음)
webhooks:
  - name: validate.externalsecret.io
    clientConfig:
      service: ...

# 클러스터 실제 상태 (cert-controller가 자동 주입)
webhooks:
  - name: validate.externalsecret.io
    clientConfig:
      caBundle: LS0tLS1CRUdJTi...  # 런타임 자동 생성값
      service: ...
```

ArgoCD가 이 diff를 감지 → sync 시도 → caBundle 제거 → cert-controller가 다시 주입 → 무한 반복 → CPU 과부하

**해결**

`ignoreDifferences`로 런타임 자동 주입 필드와 k8s 기본값 필드를 diff 비교에서 제외:

```yaml
ignoreDifferences:
  - group: admissionregistration.k8s.io
    kind: ValidatingWebhookConfiguration
    jsonPointers:
      - /webhooks/0/clientConfig/caBundle   # cert-controller 자동 주입 TLS 인증서
      - /webhooks/1/clientConfig/caBundle
  - group: apps
    kind: Deployment
    jsonPointers:
      - /spec/template/metadata/annotations  # 런타임 annotation
      - /spec/progressDeadlineSeconds        # k8s 기본값 (600)
      - /spec/revisionHistoryLimit           # k8s 기본값 (10)
      - /spec/strategy                       # k8s 기본값 (RollingUpdate)
syncOptions:
  - RespectIgnoreDifferences=true  # ignoreDifferences가 실제로 적용되도록
```

**ignoreDifferences 사용 기준**

무시하는 필드가 두 종류야:
- `caBundle` - cert-controller가 런타임에 자동 주입하는 TLS 인증서
- `progressDeadlineSeconds`, `revisionHistoryLimit`, `strategy` - Helm chart에 명시하지 않아도 k8s가 자동으로 채우는 기본값

둘 다 "사람이 의도적으로 설정하는 값"이 아니라서 팀원 설정이 무시될 위험 없음.

---

### 8. ArgoCD external-secrets Application 이름 불일치 - sync 실패 지속

**증상**
```
external-secrets-operator   OutOfSync   Healthy
Skipping auto-sync: already attempted sync to 2.1.0 with timeout 5s
argocd-application-controller-0   1274m+   CPU 지속
```

**원인**

ArgoCD Application 이름(`external-secrets-operator`)과 클러스터에 이미 존재하는 Helm release 이름(`external-secrets`)이 달랐다.

ArgoCD는 Helm 배포 시 Application 이름을 Helm release 이름으로 사용한다. 이름이 다르면 기존 release를 인수하지 못하고 새 release로 같은 리소스를 배포하려 시도한다. CRD, Deployment, ValidatingWebhookConfiguration 등이 이미 존재하는데 다른 release가 소유권을 주장하면서 충돌이 발생했다.

```
# 클러스터 실제 Helm release
sh.helm.release.v1.external-secrets.v1

# ArgoCD Application 이름 → Helm release 이름으로 사용
metadata:
  name: external-secrets-operator  ← 불일치
```

**해결 순서**

리소스 보호를 위해 단계적으로 진행:

1단계 - prune 비활성화 (이름 변경 중 리소스 삭제 방지):
```yaml
syncPolicy:
  automated:
    prune: false
```

2단계 - Application 이름을 기존 Helm release 이름과 일치시킴:
```yaml
metadata:
  name: external-secrets  # external-secrets-operator → external-secrets
```

3단계 - prune 복구 + retry 설정 추가:
```yaml
syncPolicy:
  automated:
    prune: true
    selfHeal: true
  retry:
    limit: 5
    backoff:
      duration: 5s
      factor: 2
      maxDuration: 3m
```

> ArgoCD Application 이름 = Helm release 이름. 처음 배포 시 반드시 일치시킬 것.

---

### 9. external-secrets 중복 배포 - ArgoCD CPU 지속 과부하

**증상**
```
argocd-application-controller-0                              1283m
external-secrets-operator-cert-controller-556d75d9b9-bndqp   266m
external-secrets-cert-controller-74ffb9df94-hg5w4            203m
```
8번 트러블슈팅(Application 이름 변경)으로 이름은 수정했지만 CPU가 계속 높은 상태.

**원인**

Application 이름을 `external-secrets-operator` → `external-secrets`로 변경했지만, 이전 이름으로 배포됐던 Deployment 3개가 클러스터에 고아 리소스로 남아있었다.

```
# 정상 세트 (external-secrets Helm release 소유)
deployment/external-secrets
deployment/external-secrets-cert-controller
deployment/external-secrets-webhook

# 고아 리소스 (이전 ArgoCD Application이 배포, 현재 관리 주체 없음)
deployment/external-secrets-operator                   ← 삭제 대상
deployment/external-secrets-operator-cert-controller   ← 삭제 대상
deployment/external-secrets-operator-webhook           ← 삭제 대상
```

cert-controller가 두 세트 동작하면서 caBundle 충돌 → ArgoCD 재시도 반복 → CPU 과부하

**해결**

고아 리소스 수동 삭제:
```bash
kubectl delete deployment external-secrets-operator external-secrets-operator-cert-controller external-secrets-operator-webhook -n external-secrets-system
kubectl delete service external-secrets-operator-webhook -n external-secrets-system
```

결과: `argocd-application-controller` 1283m → 362m으로 정상화.

> ArgoCD Application 이름 변경 시 이전 이름으로 배포된 리소스가 고아로 남을 수 있다. 이름 변경 후 반드시 클러스터에 중복 리소스가 없는지 확인할 것.

---

## 향후 개선 사항

### 구조화 로깅 (slog 도입)

현재 Go 서비스들이 평문 로그를 출력해 Grafana에서 레벨별 필터링이 불가능하다.
```
2026/03/20 06:46:51 Loaded 27 questions from database into memory
```
`log/slog`로 교체하면 JSON 구조화 로그로 레벨별 필터링이 가능해진다.
```json
{"time":"2026-03-20T06:46:51Z","level":"INFO","msg":"Loaded 27 questions","count":27}
```

### 로그 레벨별 Retention 전략

| 레벨 | 보관 기간 | 비고 |
|------|----------|------|
| ERROR | 30일 | 장애 원인 분석 |
| WARN | 14일 | 이상 징후 추적 |
| INFO | 3일 | 현재 적용 중 |
| 결제/보안 | 5년 | 전자금융거래법 의무 (실서비스 기준) |

### 분산 트레이싱 도입 검토

현재 서비스 간 요청 흐름 추적이 불가능하다. Istio(사이드카) + OpenTelemetry Collector + Grafana Tempo 조합으로 코드 수정 없이 분산 트레이싱 구현 가능. 전 서비스 적용 및 리소스 증가를 고려해 팀 합의 후 진행 예정.
