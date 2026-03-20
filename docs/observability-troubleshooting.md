# Observability 스택 구축 및 트러블슈팅

> **문서 작성 원칙**: 이 문서는 반드시 **성과 중심**으로 작성한다.
> 트러블슈팅 내용을 추가할 때는 항상 상단 "성과 요약" 테이블을 먼저 업데이트할 것.
> Before / After / 효과(수치) 세 컬럼을 모두 채워야 한다.

## 성과 요약

| 항목 | Before | After | 효과 |
|------|--------|-------|------|
| 로그 수집량 | 클러스터 전체 (~90개 파드) | pawfiler 네임스페이스만 (~11개 파드) | **89% 감소** |
| S3 스토리지 비용 | Loki retention 7일 | retention 3일 | **약 50% 절감** |
| ArgoCD CPU | application-controller 1274m | 317m | **75% 감소** |
| ArgoCD Sync | external-secrets OutOfSync 반복 | Synced/Healthy 정상화 | CRD 256KB 한도 해결 |
| 보안 | Grafana 패스워드 평문 ConfigMap | Kubernetes Secret 참조 | 크리덴셜 노출 제거 |
| 가시성 | 로그 파이프라인 없음 | Fluent-bit → Loki → Grafana | 서비스 로그 실시간 조회 가능 |
| Fluent-bit 안정성 | CrashLoopBackOff (loki output 옵션 오류) | Running 정상화 | 로그 수집 중단 해결 |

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
mkdir /loki/index_cache: permission denied
```

**원인**

StatefulSet에 `securityContext`가 없어서 PVC 볼륨이 root 소유로 생성됐고, Loki 컨테이너(UID 10001)가 쓰기 권한을 얻지 못했다. `fsGroup`만 추가해도 기존 PVC는 이미 root 권한으로 생성된 상태라 해결되지 않았다.

**해결 - initContainer로 권한 강제 변경**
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

Loki 3.0에서 S3 설정 형식이 변경됐다. 기존 단일 URL 방식(`s3://bucket-name`)은 버킷명을 파싱하지 못해 빈 값으로 전달된다.

**해결**
```yaml
# 변경 전 (Loki 2.x 방식)
aws:
  s3: s3://pawfiler-loki-chunks

# 변경 후 (Loki 3.x 방식)
aws:
  bucketnames: pawfiler-loki-chunks
  region: ap-northeast-2
```

---

### 3. Fluent-bit 전체 클러스터 로그 수집 - S3 비용 낭비

**증상**

Fluent-bit이 클러스터 전체 로그를 수집하고 있었다. 실제 서비스 파드(pawfiler)는 전체의 약 11%에 불과했다.

| 네임스페이스 | 파드 수 | 비고 |
|-------------|--------|------|
| kube-system | ~30개 | aws-node, ebs-csi, kube-proxy 등 |
| monitoring | ~20개 | fluent-bit, prometheus, grafana 등 |
| argocd | 7개 | ArgoCD 컴포넌트 |
| 기타 시스템 | ~14개 | external-secrets, honeybeepf, karpenter |
| **pawfiler** | **11개** | **실제 서비스 파드** |

**해결**

Fluent-bit에 네임스페이스 필터 추가:
```ini
[FILTER]
    Name    grep
    Match   kube.*
    Regex   $kubernetes['namespace_name'] pawfiler
```
→ 로그 수집량 약 **89% 감소**, S3 비용 대폭 절감

---

### 4. Fluent-bit health check 로그 필터링 미작동

**증상**

네임스페이스 필터 적용 후에도 health check 로그가 계속 수집됨:
```
INFO: 10.0.3.55:30974 - "GET /health HTTP/1.1" 200 OK
```

**원인**

`Merge_Log On` 설정으로 컨테이너 로그가 JSON 파싱되면서 `log` 필드가 최상위로 분해된다. `Exclude log` 패턴이 적용되는 시점에는 `log` 필드가 이미 사라진 상태라 매칭이 동작하지 않았다.

추가로 버퍼 크기 부족 경고도 발견:
```
[warn] cannot increase buffer: current=32000 requested=64768 max=32000
```

**해결 - 단순 문자열 매칭 + 버퍼 증가**
```ini
[FILTER]
    Name    grep
    Match   kube.*
    Exclude log /health
    Exclude log /ready
    Exclude log /ping

[INPUT]
    Buffer_Chunk_Size 64KB
    Buffer_Max_Size   128KB
```

---

### 5. ArgoCD application-controller CPU 과부하 - CRD 256KB 한도 초과

**증상**
```
argocd-application-controller-0   1274m   (정상 200~400m)
Failed sync attempt: CustomResourceDefinition "clustersecretstores.external-secrets.io"
is invalid: metadata.annotations: Too long: must have at most 262144 bytes
```

**원인**

기존 `kubectl apply`(client-side apply)는 이전 상태 전체를 `last-applied-configuration` annotation에 저장한다. external-secrets CRD처럼 스펙이 큰 리소스는 이 annotation이 256KB를 초과해 sync가 반복 실패하고, ArgoCD가 계속 재시도하면서 CPU를 점유했다.

```
client-side: annotation에 CRD 전체 저장 → 300KB+ → 한도 초과
server-side: 필드 소유권만 추적 → 경량
```

**해결**

ArgoCD Application에 `ServerSideApply=true` 추가:
```yaml
syncOptions:
  - ServerSideApply=true
```

---

### 6. ArgoCD external-secrets OutOfSync - cert-controller 런타임 필드 충돌

**증상**
```
external-secrets   OutOfSync   Healthy
argocd-application-controller-0   1274m+   CPU 지속
```

**원인**

external-secrets Helm chart 배포 시 `cert-controller`가 런타임에 `ValidatingWebhookConfiguration`의 `caBundle` 필드에 TLS 인증서를 자동 주입한다. ArgoCD는 Git에 없는 이 필드를 diff로 감지해 sync를 시도하고, sync하면 caBundle이 제거되고, cert-controller가 다시 주입하는 무한 반복이 발생했다.

```yaml
# Git 정의 (caBundle 없음)
clientConfig:
  service: ...

# 클러스터 실제 상태 (cert-controller 자동 주입)
clientConfig:
  caBundle: LS0tLS1CRUdJTi...
  service: ...
```

**해결**

`ignoreDifferences`로 런타임 자동 주입 필드와 k8s 기본값 필드를 diff 비교에서 제외:

```yaml
ignoreDifferences:
  - group: admissionregistration.k8s.io
    kind: ValidatingWebhookConfiguration
    jsonPointers:
      - /webhooks/0/clientConfig/caBundle
      - /webhooks/1/clientConfig/caBundle
  - group: apps
    kind: Deployment
    jsonPointers:
      - /spec/template/metadata/annotations
      - /spec/progressDeadlineSeconds
      - /spec/revisionHistoryLimit
      - /spec/strategy
syncOptions:
  - RespectIgnoreDifferences=true
```

> `ignoreDifferences` 대상은 cert-controller가 자동 주입하는 값, k8s가 자동으로 채우는 기본값만 포함. 팀원이 의도적으로 설정하는 값은 포함하지 않는다.

---

### 7. Fluent-bit CrashLoopBackOff - loki output 미지원 옵션

**증상**
```
fluent-bit-nc27h   0/1   CrashLoopBackOff
[error] [config] loki: unknown configuration property 'buffer_chunk_size'
[error] [engine] output initialization failed
```

**원인**

트러블슈팅 #4에서 버퍼 경고 해결을 위해 `Buffer_Chunk_Size`, `Buffer_Max_Size`를 `[OUTPUT]` 섹션에 추가했는데, 이 옵션들은 `[INPUT]` 전용 옵션이다. fluent-bit 3.0의 loki output 플러그인은 이 옵션을 인식하지 못해 초기화 단계에서 실패했다.

**해결**

`[OUTPUT]` 섹션에서 두 옵션 제거:
```yaml
# 제거
Buffer_Chunk_Size 64KB
Buffer_Max_Size   128KB
```

> 버퍼 설정이 필요하다면 `[INPUT]` 섹션에 추가해야 한다.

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
