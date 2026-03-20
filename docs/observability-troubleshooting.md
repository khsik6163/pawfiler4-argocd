# Observability 트러블슈팅 기록

## 배경

파드 로그를 모니터링하기 위해 Fluent-bit → Loki → Grafana 스택을 구성했다.
구성 후 실제 로그를 확인하는 과정에서 아래 문제들을 발견하고 수정했다.

---

## 문제 1: Loki CrashLoopBackOff - 권한 오류

### 증상
```
kubectl get pods -n monitoring
loki-0   0/1   CrashLoopBackOff   51 (2m18s ago)   3h58m
```

### 원인
![loki permission denied 에러](./images/loki-permission-denied.png)

```
mkdir /loki/index_cache: permission denied
error initialising module: store
```
PVC는 마운트됐지만 Loki 컨테이너가 `/loki` 디렉토리에 쓰기 권한이 없었다.
StatefulSet에 `securityContext`의 `fsGroup` 설정이 누락되어 있었다.

### 해결 시도 1 - securityContext 추가
`loki.yaml` StatefulSet spec에 securityContext 추가:
```yaml
securityContext:
  fsGroup: 10001
  runAsUser: 10001
  runAsNonRoot: true
```
→ 기존 PVC 볼륨이 root 권한으로 생성되어 있어서 fsGroup만으로는 해결 안 됨.
PVC 삭제 후 재생성해도 `/loki/compactor: permission denied` 에러 지속.

### 해결 시도 2 - initContainer로 권한 강제 변경
파드 시작 전 root로 디렉토리 권한을 변경하는 initContainer 추가:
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
→ PVC 권한 문제 해결. 그러나 새로운 에러 발생:
```
InvalidParameter: minimum field size of 1, GetObjectInput.Bucket
```

### 해결 시도 3 - S3 설정 형식 수정
Loki 3.0에서 `storage_config.aws.s3` 단일 URL 형식이 deprecated됨.
`bucketnames`와 `region`을 분리해서 설정해야 함:
```yaml
# 잘못된 형식
aws:
  s3: s3://pawfiler-loki-chunks
  region: ap-northeast-2

# 수정된 형식
aws:
  bucketnames: pawfiler-loki-chunks
  region: ap-northeast-2
```

---

## 문제 2: Loki S3 URL 형식 오류

### 증상
Loki 설정에서 S3 버킷 URL 형식이 잘못되어 있었다.

### 원인
```yaml
# 잘못된 형식
s3: s3://ap-northeast-2/pawfiler-loki-chunks
```
리전을 URL에 포함시키면 안 된다. 리전은 별도 `region` 필드로 설정해야 한다.

### 해결
```yaml
# 수정된 형식
s3: s3://pawfiler-loki-chunks
region: ap-northeast-2
```

---

## 문제 3: Grafana 패스워드 하드코딩

### 증상
```yaml
env:
- name: GF_SECURITY_ADMIN_PASSWORD
  value: "admin"
```
패스워드가 평문으로 Git에 노출되어 있었다.

### 원인
초기 구성 시 편의를 위해 하드코딩했으나 보안상 문제가 있다.
프라이빗 레포라도 팀원 전체에게 노출되고, Git history에 영구적으로 남는다.

### 해결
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
```
```yaml
env:
- name: GF_SECURITY_ADMIN_PASSWORD
  valueFrom:
    secretKeyRef:
      name: grafana-secret
      key: admin-password
```

> 추후 개선: AWS Secrets Manager + External Secrets Operator 연동 고려

---

## 문제 4: 로그 노이즈 - 전체 클러스터 로그 수집

### 증상
Fluent-bit이 `/var/log/containers/*.log` 전체를 수집하고 있어서
`kube-system`, `monitoring` 등 불필요한 시스템 로그까지 S3에 쌓이고 있었다.

### 원인
초기 설정에 네임스페이스 필터링이 없었다.

실제 클러스터 파드 분포를 확인한 결과:

| 네임스페이스 | 파드 수 | 비고 |
|-------------|--------|------|
| kube-system | ~30개 | aws-node, ebs-csi, kube-proxy 등 시스템 파드 |
| monitoring | ~20개 | fluent-bit, prometheus, grafana 등 |
| argocd | 7개 | ArgoCD 컴포넌트 |
| external-secrets-system | 6개 | - |
| honeybeepf | 6개 | - |
| karpenter | 2개 | - |
| kuberay-system | 1개 | - |
| **pawfiler** | **11개** | **실제 서비스 파드** |
| 합계 | ~100개 | - |

필터링 전에는 전체 로그의 약 **89%가 서비스와 무관한 시스템 로그**였다.
pawfiler 네임스페이스만 수집하도록 변경하면 로그 수집량을 약 89% 감소시킬 수 있다.

### 해결
Fluent-bit 설정에 필터 추가:
```ini
# pawfiler 네임스페이스만 통과
[FILTER]
    Name    grep
    Match   kube.*
    Regex   $kubernetes['namespace_name'] pawfiler

# health check / 정상 응답 노이즈 제거
[FILTER]
    Name    grep
    Match   kube.*
    Exclude log .*GET /health.*
    Exclude log .*GET /ready.*
    Exclude log .*GET /ping.*
    Exclude log .*"status":200.*
    Exclude log .*" 200 .*
```

---

## 향후 개선 사항

### 구조화 로깅 (slog 도입)
현재 모든 Go 서비스가 표준 `log` 패키지를 사용하고 있어 로그가 평문으로 출력된다.
```
2026/03/19 10:00:00 failed to connect: timeout
```
`log/slog`로 교체하면 JSON 구조화 로그가 출력되어 Grafana에서 레벨별 필터링이 가능해진다.
```json
{"time":"2026-03-19T10:00:00Z","level":"ERROR","msg":"failed to connect","error":"timeout"}
```
- community 서비스부터 우선 적용 예정
- 팀 전체 적용은 별도 브랜치로 PR 진행 필요

### 로그 레벨별 Retention 전략
| 레벨 | 보관 기간 | 비고 |
|------|----------|------|
| ERROR | 30일 | 장애 원인 분석 |
| WARN | 14일 | 이상 징후 추적 |
| INFO | 7일 | 디버깅용 |
| 결제/보안 | 5년 | 전자금융거래법 의무 (실서비스 기준) |

현재는 단일 retention(7일) 적용 중. 구조화 로깅 도입 후 레벨별 분리 예정.

### OpenTelemetry 도입 검토
현재 구조에서는 서비스 간 요청 흐름 추적이 불가능하다.
OTel 도입 시 분산 트레이싱으로 병목 지점을 특정할 수 있으나,
전 서비스 SDK 적용 및 collector 배포가 필요해 팀 전체 합의 후 진행 필요.
