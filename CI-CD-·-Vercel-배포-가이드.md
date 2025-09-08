# CI/CD (Vercel)

## 브랜치 전략

- Preview: `feature/**`, `develop`, PR
- Production: `main`, `release/**`

## 동작 순서

1. 환경 동기화: `vercel pull` (preview/prod)
2. 프리빌드: `vercel build`
3. 배포: `vercel deploy` (preview / `--prod`)

## GitHub Actions

- 워크플로우: `.github/workflows/deploy.yml`
- Node 22, pnpm 9.1.0 사용
- PR 시 Preview URL 자동 코멘트

## Secrets

- `VERCEL_TOKEN`
- `VERCEL_ORG_ID`
- `VERCEL_PROJECT_ID`

## Vercel App Dashboard 설정 최적화

1. Vercel Functions 설정
- Function Region을 Seoul 로 설정
-> API 속도와 사용자 경험을 크게 향상 시킴
[참고] https://divheer.tistory.com/487

2. 도메인을 통해 개발 환경, 운영 환경 분리하기
[참고] https://velog.io/@lovelys0731/Vercel%EB%A1%9C-React-%ED%94%84%EB%A1%9C%EC%A0%9D%ED%8A%B8%EB%A5%BC-%EB%B0%B0%ED%8F%AC%ED%95%B4-%EB%B3%B4%EC%9E%90-2-Vercel%EB%A1%9C-%EA%B0%9C%EB%B0%9C-%ED%99%98%EA%B2%BD%EA%B3%BC-%EC%9A%B4%EC%98%81-%ED%99%98%EA%B2%BD-%EB%B6%84%EB%A6%AC%ED%95%98%EA%B8%B0