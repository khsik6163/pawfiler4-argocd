# Infrastructure Configuration

이 디렉토리는 EKS 클러스터에 필요한 인프라 설정 파일들을 포함합니다.

## 파일 설명

- `gatewayclass.yaml`: AWS Load Balancer Controller용 GatewayClass
- `kubecost-values.yaml`: Kubecost Helm values (공식 이미지 사용)

## 적용 방법

```bash
# GatewayClass 적용
kubectl apply -f infrastructure/gatewayclass.yaml

# Kubecost 설치
helm install kubecost oci://public.ecr.aws/kubecost/cost-analyzer \
  --version 2.4.0 \
  -n kubecost \
  --create-namespace \
  -f infrastructure/kubecost-values.yaml
```
