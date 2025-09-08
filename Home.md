## PADO Frontend Wiki

> 스터디 통합 관리 플랫폼 ‘PADO’의 프론트엔드 위키입니다.  
> **팀 온보딩**, **협업 규칙**, **배포 정책**, **개발 가이드**를 제공합니다.

---

### 🚀 빠른 시작 (Quick Start)

- **요구사항**
  - **Node.js**: v22
  - **pnpm**: v9.1.0 (Corepack 권장: `corepack enable`)

- **설치/실행**
  ```bash
  pnpm install
  pnpm dev
  ```

- **접속 정보**
  - **Local App**: http://localhost:5173
  - **Mock API**: http://localhost:8080

- **환경 변수(.env)**
  ```bash
  VITE_API_BASE_URL=http://localhost:8080
  ```
  - 실제 개발/프로덕션 API 주소는 **개별 공유** 혹은 **Vercel 환경 변수**로 관리

---

### 🤝 협업 규칙 (Collaboration)

- **브랜치 전략 · 배포**
  - **Preview**: `feature/**`, `develop`, **모든 Pull Request**
  - **Production**: `main`, `release/**`
  - **파이프라인**: GitHub Actions + Vercel CLI (자동 배포)

- **커밋 컨벤션(축약)**
  - **형식**: `<type>(<scope>): <subject>` (+ body, footer 선택)
  - **type**: feat, fix, docs, design, style, refactor, test, chore, build, ci, perf
  - **scope**: router, dashboard, notice, api, auth, styles 등
  - **예시**
    ```text
    feat(dashboard): 랭킹 모달 오픈 및 스켈레톤 추가

    - 랭킹 아이템 클릭 시 모달 오픈
    - 아바타·닉네임 표시, 빈 상태 처리

    Closes #123
    ```
    ```text
    fix(router): 사이드바 접힘 상태에서 active 스타일 유지
    ```

---

### 🧭 개발 가이드 (Development Guide)

- **경로 별칭**
  - 루트 별칭 **`@/`** 사용
    ```ts
    import { Router } from '@/routes';
    import { Layout } from '@/components/layout';
    ```

- **라우팅 개요**
  - **중앙 라우터**: `src/routes/Router.tsx`
  - **경로 상수**: `src/constants/routes.ts`
  - **페이지 파일**: `src/pages/*` — 도메인별 **캡슐화**

- **레이아웃 사용**
  - 공통 레이아웃(**헤더·사이드바**) 기반
    ```tsx
    // Layout 타입 예시
    <Layout layoutType="header-sidebar" />
    ```

- **스타일 가이드**
  - **Tailwind CSS v4** 사용
  - 테마/팔레트: `src/styles/theme.css`
  - 상태/반응형: **Tailwind 유틸** 우선

- **Mock API**
  - `json-server` 사용, `pnpm dev` 실행 시 함께 동작
  - 기본 주소: `http://localhost:8080` (환경 변수 **`VITE_API_BASE_URL`** 주입)

- **추가 권장**
  - 폴더별 **`index.ts`는 배럴(export 집결) 용도만** 사용
  - 페이지 전용 컴포넌트/훅/타입은 **해당 페이지 폴더 내부**에 위치(캡슐화)

---

### 📂 프로젝트 구조 (요약)

```text
src
├── api/        # Axios·요청 유틸
├── assets/     # 이미지·폰트·SVG
├── components/ # 공용·레이아웃 컴포넌트
├── constants/  # 상수(경로/설정)
├── contexts/   # React Context
├── stores/     # Zustand 전역 상태
├── hooks/      # 커스텀 훅
├── pages/      # 페이지(도메인별 캡슐화)
├── routes/     # 라우팅 설정/경로 상수
├── styles/     # 전역 스타일·테마
├── types/      # 공통 타입
├── utils/      # 순수 유틸 함수
└── App.tsx
```

- 페이지 전용 컴포넌트/훅/타입은 **해당 페이지 폴더에 캡슐화**
- 폴더별 **`index.ts`는 배럴(Export 집결) 용도만 사용**

---

### 🔧 스크립트 & 팁 (Scripts & Tips)

- **주요 스크립트**
  - `pnpm dev`: **앱 + Mock API 동시 실행**
  - `pnpm dev:app`: **앱 개발 서버**
  - `pnpm dev:mock`: **Mock API 서버**
  - `pnpm build`: **프로덕션 빌드**
  - `pnpm preview`: **빌드 프리뷰**
  - `pnpm lint`, `pnpm format`: **코드 검사/포맷**

- **개발 팁**
  - **Corepack** 사용 시 `packageManager`에 지정된 pnpm 버전 **자동 적용**
  - Node 버전 전환은 **nvm/volta 권장**