# Observability 스택 트러블슈팅

> 날짜: 2026-03-19

## 1. Loki CrashLoopBackOff

**에러**
```
level=error msg="validating config" err="CONFIG ERROR: invalid compactor config: compactor.delete-request-store should be configured when retention is enabled"
```

**원인**  
`retention_enabled: true` 설정 시 `delete_request_store` 필드가 필수인데 누락됨.

**해결**  
`loki.yaml` compactor 설정에 `delete_request_store: s3` 추가.

```yaml
compactor:
  working_directory: /loki/compactor
  retention_enabled: true
  delete_request_store: s3
```

---

## 2. Grafana CrashLoopBackOff

**에러**
```
GF_PATHS_DATA='/var/lib/grafana' is not writable.
mkdir: can't create directory '/var/lib/grafana/plugins': Permission denied
```

**원인**  
PVC 마운트 시 `/var/lib/grafana` 디렉토리 권한이 Grafana 프로세스(UID 472)와 맞지 않음.

**해결**  
`grafana.yaml` Pod spec에 `securityContext` 추가.

```yaml
securityContext:
  fsGroup: 472
  runAsUser: 472
```
