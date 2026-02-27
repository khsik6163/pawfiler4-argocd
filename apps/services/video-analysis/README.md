# 📁 Video Analysis Service

딥페이크 영상 분석을 담당하는 마이크로서비스

## 구성

- **deployment.yaml**: Video Analysis gRPC 서비스 (Python)

## 서비스

- Port: 50054
- 언어: Python
- 프로토콜: gRPC
- 기능: 영상 업로드, 딥페이크 분석, 결과 조회

## 환경 변수

- `PORT`: gRPC 포트 (기본: 50054)
- `KAFKA_BOOTSTRAP_SERVERS`: Kafka 브로커 주소
- `SAGEMAKER_ENDPOINT`: SageMaker 추론 엔드포인트

## 외부 의존성

- AWS SageMaker (딥페이크 모델)
- Kafka (이벤트 발행)
