# 📁 Quiz Service

퀴즈 게임 로직을 담당하는 마이크로서비스

## 구성

- **deployment.yaml**: Quiz gRPC 서비스 (Go)
- **proxy.yaml**: REST → gRPC 프록시 (Node.js)

## 서비스

### Quiz Service (gRPC)
- Port: 50052
- 언어: Go
- DB: RDS PostgreSQL
- 기능: 문제 생성, 답안 검증, 통계 관리

### Quiz Proxy (REST)
- Port: 3001
- 언어: Node.js
- 역할: HTTP REST → gRPC 변환
- 연결: quiz-service:50052

## 환경 변수

**Quiz Service**
- `DATABASE_URL`: PostgreSQL 연결 문자열
- `PORT`: gRPC 포트 (기본: 50052)

**Quiz Proxy**
- `QUIZ_SERVICE_URL`: Quiz Service 주소 (기본: quiz-service:50052)
- `PORT`: HTTP 포트 (기본: 3001)
