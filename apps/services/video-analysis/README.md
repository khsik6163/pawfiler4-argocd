# Video Analysis Service - 동영상 서빙 전용

## 역할

- 동영상 업로드/다운로드
- S3 스트리밍
- 메타데이터 추출

**AI 분석은 `ai-orchestration` 서비스로 분리됨**

## 배포

ArgoCD가 자동으로 배포합니다.

## 설정

- `ENABLE_AI_ANALYSIS: false` - AI 분석 비활성화
- `S3_BUCKET: pawfiler-videos` - 동영상 저장소
