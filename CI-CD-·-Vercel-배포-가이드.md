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