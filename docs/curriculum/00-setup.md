# 0단계: 환경 준비 & 프로젝트 생성

## 이 단계에서 배우는 것

- Astro 프로젝트를 처음부터 생성하는 방법
- Astro 프로젝트의 디렉토리 구조와 각 폴더의 역할
- 개발 서버를 띄우고 변경 사항을 실시간으로 확인하는 방법

## React(CRA/Vite)와 무엇이 다른가

|                 | CRA / Vite + React          | Astro                                 |
| --------------- | --------------------------- | ------------------------------------- |
| 진입점          | `src/index.tsx` + `App.tsx` | `src/pages/index.astro`               |
| 라우팅          | React Router 별도 설치      | 파일 시스템 기반 (Next.js와 유사)     |
| 기본 출력       | JS 번들 + hydration         | **HTML 정적 출력 (JS 없음이 기본)**   |
| 컴포넌트 확장자 | `.tsx` / `.jsx`             | `.astro` (+ `.tsx`도 함께 쓸 수 있음) |

Astro의 핵심 철학은 **"기본적으로 JS를 클라이언트에 보내지 않는다"**는 것이다. 인터랙티브한 부분에만 선택적으로 JS를 붙인다 (이건 6단계에서 다룬다).

## 할 일

### 1. Node.js 버전 확인

```bash
node -v   # 18.x 이상이어야 한다
```

18 미만이라면 [Node.js 공식 사이트](https://nodejs.org)에서 LTS 버전을 설치한다.

### 2. Astro 프로젝트 생성

이 저장소 루트(`wnsxk2-log/`)에서 실행한다.

```bash
npm create astro@latest .
```

대화형 설정이 시작된다. 다음 선택을 권장한다.

- **템플릿**: `Empty` (비어있는 것에서 시작 — 직접 만들어 배우기 위해)
- **TypeScript**: `Strict` (엄격 모드 권장)
- **의존성 설치**: `Yes`
- **git 초기화**: `Yes` (아직 git이 없으면)

> 다른 선택을 해도 괜찮다. 단, 나중에 바꾸기 번거로우니 TypeScript는 처음부터 켜두자.

### 3. 생성된 구조 살펴보기

```
wnsxk2-log/
├── src/
│   └── pages/
│       └── index.astro   ← 첫 번째 페이지
├── public/               ← 정적 파일 (이미지, favicon 등)
├── astro.config.mjs      ← Astro 설정 파일
├── tsconfig.json
└── package.json
```

`src/pages/` 안의 `.astro` 파일이 URL 경로가 된다.
`src/pages/index.astro` → `/`
`src/pages/about.astro` → `/about`

### 4. 개발 서버 실행

```bash
npm run dev
```

브라우저에서 `http://localhost:4321`을 열어본다.

### 5. 첫 수정 해보기

`src/pages/index.astro`를 열어 HTML 내용을 아무렇게나 바꿔보고 브라우저에서 즉시 반영되는지 확인한다. 파일을 저장하면 새로고침 없이 업데이트된다.

## 검증 — 이게 됐다는 걸 어떻게 아는가

- [x] `npm run dev` 실행 시 오류 없이 서버가 뜬다.
- [x] `http://localhost:4321`에서 페이지가 보인다.
- [x] `src/pages/index.astro`를 수정하면 브라우저에 즉시 반영된다.
- [x] 브라우저 개발자 도구 → Network 탭에서 페이지 로드 시 별도 JS 번들이 없거나 최소한임을 확인한다 (Astro의 "Zero JS" 철학).

## 막히면

- `npm create astro` 실행 중 에러가 나면: Node.js 버전을 확인하고, `npm cache clean --force` 후 재시도.
- 포트 4321이 이미 사용 중이라면: `npm run dev -- --port 3000` 으로 다른 포트를 지정한다.
- `.` 에 생성하면 기존 파일 덮어쓰기 경고가 나올 수 있다 — `curriculum/`, `checklist.md` 등은 Astro가 건드리지 않으므로 안전하다.
- 그래도 막히면 에러 메시지 전체를 가져와서 물어봐라.

## 더 깊이 (선택)

- [Astro 공식 문서 — 프로젝트 구조](https://docs.astro.build/ko/basics/project-structure/)
- [왜 Astro인가? — Astro의 설계 철학](https://docs.astro.build/ko/concepts/why-astro/)
