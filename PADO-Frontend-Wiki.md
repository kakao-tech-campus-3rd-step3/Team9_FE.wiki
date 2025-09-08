# PADO Frontend Wiki

> 스터디 통합 관리 플랫폼 ‘PADO’의 프론트엔드 위키입니다.  
> 팀 온보딩, 협업 규칙, 배포 정책, 개발 가이드를 제공합니다.


### 🚀 빠른 시작 (Quick Start)
- **요구사항**: Node.js v22, pnpm v9.1.0 (Corepack 권장: `corepack enable`)

- **설치/실행**:
    ```bash
    pnpm install
    pnpm dev
    ```

- **Local App**: http://localhost:5173 / **Mock API**: http://localhost:8080

- **환경 변수(.env)**:
    ```bash
    VITE_API_BASE_URL=http://localhost:8080
    ```
- **실제 개발/프로덕션 API 주소는 Vercel 환경 변수로 관리**

---

### 🤝 협업 규칙 (Collaboration)
- **브랜치 전략·배포**
  - **Preview**: `feature/**`, `develop`, 모든 Pull Request
  - **Production**: `main`, `release/**`
  - **파이프라인**: GitHub Actions + Vercel CLI (자동 배포)

- **커밋 컨벤션(축약)**
  - **형식**: `<type>(<scope>): <subject>` (+ body, footer 선택)
  - **type**: feat, fix, docs, design, style, refactor, test, chore, build, ci, perf
  - **scope**: 변경 영역(예: router, dashboard, notice, api, auth, styles 등)
  - **예시**:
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
- 페이지 전용 컴포넌트/훅/타입은 해당 페이지 폴더에 캡슐화
- 폴더별 `index.ts`는 배럴(Export 집결) 용도로만 사용

---

### 🖋️ 네이밍 & 코드 스타일
- **네이밍**
  - 폴더: kebab-case (예: common-hooks)
  - 컴포넌트: PascalCase.tsx (예: SubmitButton.tsx)
  - 일반 TS: camelCase.ts (예: apiClient.ts)
  - boolean 접두사: is/has/should (예: isLoading)

- **스타일/도구**
  - ESLint 9, Prettier 3, Tailwind CSS v4

---

### 📚 문서(위키)
- Getting Started — 개발 환경 상세 설정
- Development Guide — 아키텍처/레이아웃/라우팅
- CI/CD (Vercel) — 브랜치 전략·배포 자동화
- Coding Conventions — 코드 스타일/네이밍/커밋 규칙
- Scripts & Tips — 유용한 스크립트/팁

페이지 생성 후 실제 위키 링크로 교체해 사용하세요.