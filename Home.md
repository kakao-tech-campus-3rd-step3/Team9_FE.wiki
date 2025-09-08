<p align="center">
  <img src="https://github.com/user-attachments/assets/0cb819ae-1209-457d-a10b-669c1aec4c34" width="260px" alt="PADO Logo">
</p>

# 파도 Frontend Wiki

> 스터디 통합 관리 플랫폼 ‘파도’의 프론트엔드 개발 위키입니다.
> 이 문서는 팀의 원활한 협업을 위한 **개발 가이드, 협업 규칙, 배포 정책** 등 상세한 정보를 제공합니다.

---

## 🤝 협업 규칙 (Collaboration)

### 브랜치 전략 및 배포
- **Preview**: `feature/**`, `develop`, 모든 `Pull Request`에서 자동 배포됩니다.
- **Production**: `main`, `release/**` 브랜치로 푸시 시 자동 배포됩니다.
- **파이프라인**: 모든 배포는 **GitHub Actions**와 **Vercel CLI**를 통해 자동화됩니다.

### 커밋 컨벤션
- **형식**: `<type>(<scope>): <subject>` 형식의 [**Conventional Commits**](https://www.conventionalcommits.org/)를 따릅니다.
- **주요 타입**:
  - **feat**: 새로운 기능
  - **fix**: 버그 수정
  - **docs**: 문서 수정
  - **design:   CSS 등 사용자 UI/UX 디자인 변경**
  - **style**: 포맷 변경(세미콜론, 공백 등)
  - **refactor**: 코드 리팩터링 (기능 변화 없음)
  - **test**: 테스트 관련 작업
  - **chore**: 유지보수, 빌드 관련
- **스코프**: `router`, `dashboard`, `api`, `auth` 등 기능 및 도메인 단위로 작성합니다.
- **예시**:
  ```text
  feat(dashboard): 랭킹 모달 기능 추가

  - 랭킹 아이템 클릭 시 상세 정보를 보여주는 모달을 구현합니다.
  - API 연동 전 스켈레톤 UI를 우선 적용합니다.

  Closes #123
  ```
---

## 🧭 개발 가이드

### 경로 별칭

  - 모든 `import` 경로는 루트를 의미하는 `@/` 별칭으로 시작합니다.

    ```ts
    import { Layout } from '@/components/layout';
    import { useAuth } from '@/hooks/useAuth';
    ```

### 코드 구조

  - **캡슐화**: 페이지(또는 특정 도메인)에서만 사용하는 컴포넌트, 훅, 타입은 **해당 페이지 폴더 내에** 위치시킵니다. 공용으로 필요할 때만 외부로 분리합니다.
  - **배럴 파일**: 각 폴더의 `index.ts`는 **모듈을 외부에 공개(export)하는 용도로만** 사용합니다.

### 라우팅

  - **중앙 관리**: 모든 라우팅 규칙은 `src/routes/Router.tsx`에서 중앙 관리합니다.
  - **경로 상수**: URL 경로는 `src/constants/routes.ts`에 상수로 정의하여 사용합니다.

### 스타일링

  - **Tailwind CSS**: 모든 스타일은 Tailwind CSS 유틸리티 클래스를 우선적으로 사용합니다.
  - **전역 테마**: 공통 색상, 폰트 등은 `src/styles/theme.css`에서 CSS 변수로 관리합니다.

### Mock API

  - `pnpm dev` 실행 시 `json-server` 기반의 Mock API가 자동으로 함께 실행됩니다.
  - **기본 주소**: `http://localhost:8080` (이 주소는 `.env`의 `VITE_API_BASE_URL`을 통해 주입됩니다.)

---

## 🔧 스크립트

  - `pnpm dev`: 개발용 앱 서버와 Mock API를 동시에 실행합니다.
  - `pnpm dev:app`: 앱 개발 서버만 단독으로 실행합니다.
  - `pnpm dev:mock`: Mock API 서버만 단독으로 실행합니다.
  - `pnpm build`: 프로덕션용으로 프로젝트를 빌드합니다.
  - `pnpm lint`: ESLint로 코드 스타일을 검사합니다.
  - `pnpm format`: Prettier로 코드 스타일을 교정합니다.