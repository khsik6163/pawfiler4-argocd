# AI Orchestration Service

Ray Serve 기반 멀티모달 딥페이크 탐지 시스템

## 구성
- Head Node: CPU (스팟)
- GPU Worker: 1~2개 (스팟, 오토스케일)
- 모델: EFS 마운트

## 배포
ArgoCD ApplicationSet이 자동 감지하여 배포

## 비용
- 최소: $248/월
- 최대: $467/월
