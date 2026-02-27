# 📁 Community Service

커뮤니티 게시판 기능을 담당하는 마이크로서비스

## 구성

- **deployment.yaml**: Community HTTP 서비스 (Go)

## 서비스

- Port: 50053
- 언어: Go
- 프로토콜: HTTP REST
- 기능: 게시글 CRUD, 피드 조회

## 환경 변수

- `PORT`: HTTP 포트 (기본: 50053)

## API 엔드포인트

- `POST /community.CommunityService/GetFeed`
- `POST /community.CommunityService/CreatePost`
- `POST /community.CommunityService/UpdatePost`
- `POST /community.CommunityService/DeletePost`
