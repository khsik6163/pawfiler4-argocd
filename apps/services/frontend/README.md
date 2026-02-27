# 📁 Frontend Service

React SPA 프론트엔드

## 구성

- **deployment.yaml**: Nginx + React 빌드 파일

## 서비스

- Port: 80
- 기술: React + Vite + Nginx
- 기능: 사용자 인터페이스

## 환경 변수 (빌드 시)

- `VITE_API_BASE_URL`: API 기본 URL
- `VITE_QUIZ_API_URL`: Quiz API URL
- `VITE_COMMUNITY_API_URL`: Community API URL
- `VITE_VIDEO_ANALYSIS_API_URL`: Video Analysis API URL
- `VITE_USE_MOCK_API`: Mock API 사용 여부

## 빌드

```bash
npm run build:prod
```

`.env.production` 파일의 환경 변수가 빌드에 포함됩니다.
