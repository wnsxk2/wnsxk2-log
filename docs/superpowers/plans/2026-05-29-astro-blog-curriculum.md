# Astro 기술 블로그 학습 커리큘럼 구현 계획

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** React/Markdown에 익숙하지만 Astro가 처음인 사용자가 스스로 기술 블로그를 만들고 GitHub Pages에 배포할 수 있도록 안내하는 단계별 학습 커리큘럼 문서 세트를 만든다.

**Architecture:** 결과물은 코드가 아니라 문서다. `curriculum/` 디렉토리에 단계별 가이드 Markdown 파일을 작성하고, 사용자는 이 문서를 따라 직접 블로그를 구현한다. 하이브리드 방식 — README + 0~2단계 문서를 먼저 완성하고, 3단계 이후는 사용자 진척에 맞춰 순차 작성한다.

**Tech Stack:** Markdown (커리큘럼 문서), Astro v4, React (Islands), MDX, GitHub Actions, GitHub Pages

---

## 파일 구조

```
wnsxk2-log/
├── docs/superpowers/plans/
│   └── 2026-05-29-astro-blog-curriculum.md   ← 이 파일
├── curriculum/
│   ├── README.md             ← 전체 지도 + 진행 안내
│   ├── 00-setup.md           ← 0단계: 환경 준비 & 프로젝트 생성
│   ├── 01-astro-components.md ← 1단계: Astro 컴포넌트 기초
│   ├── 02-layouts-routing.md  ← 2단계: 레이아웃 & 라우팅
│   ├── (진척에 맞춰 작성)
│   ├── 03-content-collections.md
│   ├── 04-list-detail.md
│   ├── 05-content-features.md
│   ├── 06-react-islands.md
│   ├── 07-styling.md
│   └── 08-deploy.md
├── checklist.md              ← 전체 진행 체크박스
└── context-notes.md          ← 결정/이유 누적 기록
```

---

## Task 1: checklist.md / context-notes.md 초기화

**Files:**
- Create: `checklist.md`
- Create: `context-notes.md`

- [ ] **Step 1: checklist.md 작성**

```markdown
# Astro 블로그 커리큘럼 — 진행 체크리스트

## 커리큘럼 문서 작성 (Claude 담당)
- [ ] curriculum/README.md
- [ ] curriculum/00-setup.md
- [ ] curriculum/01-astro-components.md
- [ ] curriculum/02-layouts-routing.md
- [ ] curriculum/03-content-collections.md (3단계 시작 전 작성)
- [ ] curriculum/04-list-detail.md
- [ ] curriculum/05-content-features.md
- [ ] curriculum/06-react-islands.md
- [ ] curriculum/07-styling.md
- [ ] curriculum/08-deploy.md

## 사용자 진행 단계
- [ ] 0단계: 환경 준비 & 프로젝트 생성
- [ ] 1단계: Astro 컴포넌트 기초
- [ ] 2단계: 레이아웃 & 라우팅
- [ ] 3단계: Content Collections로 글 관리
- [ ] 4단계: 글 목록 & 상세 페이지
- [ ] 5단계: 콘텐츠 기능 강화
- [ ] 6단계: React 섬(Islands) 붙이기
- [ ] 7단계: 스타일링 마무리
- [ ] 8단계: GitHub Pages 배포

## 최종 검증
- [ ] `npm run build` 오류 없이 통과
- [ ] GitHub Pages URL에서 글 목록 확인
- [ ] 글 상세 페이지 확인
- [ ] 다크모드 토글 동작 확인
- [ ] React 섬 인터랙션 확인
```

- [ ] **Step 2: context-notes.md 작성**

```markdown
# Context Notes — Astro 블로그 커리큘럼

결정 사항과 이유를 이 파일에 누적 기록한다.
각 항목은 "결정 — 이유" 형식으로 작성한다.

---

## 초기 설계 결정 (2026-05-29)

- **결과물 형태: 학습형 커리큘럼** — 사용자가 직접 구현하며 Astro를 배우는 방식 선택. 완성된 코드를 받는 것보다 학습 효과가 높음.
- **범위: MVP + 콘텐츠 강화 + React 섬** — 발견성/SEO(RSS, 사이트맵, OG 이미지)는 이번 범위 밖. 8단계 이후 확장 여지로만 언급.
- **배포 대상: GitHub Pages** — GitHub Actions로 자동 배포. 무료이고 개발자 친화적.
- **문서 작성 시점: 하이브리드** — README + 0~2단계 먼저 완성. 3단계 이후는 사용자 진척에 맞춰 순차 작성.

---

<!-- 아래에 진행하면서 결정 사항을 추가한다 -->
```

- [ ] **Step 3: 커밋**

```bash
git add checklist.md context-notes.md
git commit -m "docs: 커리큘럼 진행 체크리스트 및 컨텍스트 노트 초기화"
```

---

## Task 2: curriculum/README.md 작성

**Files:**
- Create: `curriculum/README.md`

- [ ] **Step 1: curriculum/ 디렉토리 생성 및 README.md 작성**

파일 내용 전체 (아래):

```markdown
# Astro 기술 블로그 학습 커리큘럼

React와 Markdown은 알지만 Astro가 처음인 사람이 기술 블로그를 만들고 GitHub Pages에 배포하기까지의 단계별 가이드다.

## 이 커리큘럼의 방식

- **직접 만들기**: 정답 코드를 통째로 주지 않는다. 각 단계 문서는 개념, 힌트, 할 일을 주고 — 코드는 네가 직접 작성한다.
- **막히면 코칭**: 검증 단계를 통과 못하거나 막히면 Claude에게 물어봐라. 그때 실제 에러 메시지를 함께 가져와야 빠르게 도움받을 수 있다.
- **진척 기록**: 각 단계를 마칠 때마다 `checklist.md`에 체크하고, 중요한 결정(예: "MDX 쓰기로 함")은 `context-notes.md`에 한 줄 남겨라.

## 단계 구성

| 단계 | 주제 | 핵심 개념 |
|---|---|---|
| [0단계](./00-setup.md) | 환경 준비 & 프로젝트 생성 | `npm create astro`, 프로젝트 구조 파악 |
| [1단계](./01-astro-components.md) | Astro 컴포넌트 기초 | `.astro` 문법, frontmatter, 정적 렌더링 |
| [2단계](./02-layouts-routing.md) | 레이아웃 & 라우팅 | 파일 기반 라우팅, `Layout.astro`, slots |
| [3단계](./03-content-collections.md) | Content Collections로 글 관리 | `src/content/`, Zod 스키마, Markdown/MDX |
| [4단계](./04-list-detail.md) | 글 목록 & 상세 페이지 | 동적 라우트 `[slug].astro`, `getCollection` |
| [5단계](./05-content-features.md) | 콘텐츠 기능 강화 | 태그/카테고리, TOC, 코드 하이라이팅, 읽는 시간 |
| [6단계](./06-react-islands.md) | React 섬(Islands) 붙이기 | `client:*` 지시어, 부분 하이드레이션 |
| [7단계](./07-styling.md) | 스타일링 마무리 | scoped styles, 다크모드 토글 |
| [8단계](./08-deploy.md) | GitHub Pages 배포 | `astro.config` site/base, GitHub Actions |

> **참고**: 3단계 이후 문서는 네가 앞 단계를 마칠 때마다 준비된다. 2단계를 끝내고 나면 3단계 문서를 요청하면 된다.

## 시작하기 전에

다음을 미리 확인해 두자.

- Node.js 18 이상 설치 여부: `node -v`
- GitHub 계정 및 저장소 준비 (배포 단계에서 필요)
- 텍스트 에디터: VS Code 권장 (Astro 공식 확장 있음)

준비됐으면 [0단계](./00-setup.md)부터 시작하자.

## 이 커리큘럼의 범위 밖

다음은 이 커리큘럼에서 다루지 않는다. 8단계를 마친 뒤 각자 확장할 수 있다.

- RSS 피드, 사이트맵
- OG 이미지 자동 생성
- 댓글 시스템 (Giscus 등 외부 연동)
- 검색 기능 (Pagefind 등)
```

- [ ] **Step 2: 커밋**

```bash
git add curriculum/README.md
git commit -m "docs: 커리큘럼 전체 지도(README) 작성"
```

---

## Task 3: curriculum/00-setup.md 작성

**Files:**
- Create: `curriculum/00-setup.md`

- [ ] **Step 1: 00-setup.md 작성**

파일 내용 전체 (아래):

```markdown
# 0단계: 환경 준비 & 프로젝트 생성

## 이 단계에서 배우는 것

- Astro 프로젝트를 처음부터 생성하는 방법
- Astro 프로젝트의 디렉토리 구조와 각 폴더의 역할
- 개발 서버를 띄우고 변경 사항을 실시간으로 확인하는 방법

## React(CRA/Vite)와 무엇이 다른가

| | CRA / Vite + React | Astro |
|---|---|---|
| 진입점 | `src/index.tsx` + `App.tsx` | `src/pages/index.astro` |
| 라우팅 | React Router 별도 설치 | 파일 시스템 기반 (Next.js와 유사) |
| 기본 출력 | JS 번들 + hydration | **HTML 정적 출력 (JS 없음이 기본)** |
| 컴포넌트 확장자 | `.tsx` / `.jsx` | `.astro` (+ `.tsx`도 함께 쓸 수 있음) |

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

- [ ] `npm run dev` 실행 시 오류 없이 서버가 뜬다.
- [ ] `http://localhost:4321`에서 페이지가 보인다.
- [ ] `src/pages/index.astro`를 수정하면 브라우저에 즉시 반영된다.
- [ ] 브라우저 개발자 도구 → Network 탭에서 페이지 로드 시 별도 JS 번들이 없거나 최소한임을 확인한다 (Astro의 "Zero JS" 철학).

## 막히면

- `npm create astro` 실행 중 에러가 나면: Node.js 버전을 확인하고, `npm cache clean --force` 후 재시도.
- 포트 4321이 이미 사용 중이라면: `npm run dev -- --port 3000` 으로 다른 포트를 지정한다.
- `.` 에 생성하면 기존 파일 덮어쓰기 경고가 나올 수 있다 — `curriculum/`, `checklist.md` 등은 Astro가 건드리지 않으므로 안전하다.
- 그래도 막히면 에러 메시지 전체를 가져와서 물어봐라.

## 더 깊이 (선택)

- [Astro 공식 문서 — 프로젝트 구조](https://docs.astro.build/ko/basics/project-structure/)
- [왜 Astro인가? — Astro의 설계 철학](https://docs.astro.build/ko/concepts/why-astro/)
```

- [ ] **Step 2: 커밋**

```bash
git add curriculum/00-setup.md
git commit -m "docs: 0단계 — 환경 준비 & 프로젝트 생성 가이드 작성"
```

---

## Task 4: curriculum/01-astro-components.md 작성

**Files:**
- Create: `curriculum/01-astro-components.md`

- [ ] **Step 1: 01-astro-components.md 작성**

파일 내용 전체 (아래):

```markdown
# 1단계: Astro 컴포넌트 기초

## 이 단계에서 배우는 것

- `.astro` 파일의 구조 (frontmatter 스크립트 + 템플릿)
- Astro 컴포넌트를 만들고 props를 전달하는 방법
- 빌드 시 서버에서만 실행되는 JS와 클라이언트 JS의 차이

## React와 무엇이 다른가

**문법 비교:**

```jsx
// React 컴포넌트 (Card.tsx)
interface Props { title: string; date: string; }

export default function Card({ title, date }: Props) {
  const formatted = new Date(date).toLocaleDateString('ko-KR');
  return <div><h2>{title}</h2><time>{formatted}</time></div>;
}
```

```astro
---
// Astro 컴포넌트 (Card.astro) — 이 블록은 빌드 시 서버에서만 실행된다
interface Props { title: string; date: string; }
const { title, date } = Astro.props;
const formatted = new Date(date).toLocaleDateString('ko-KR');
---

<!-- 이 아래가 HTML 템플릿 -->
<div>
  <h2>{title}</h2>
  <time>{formatted}</time>
</div>
```

핵심 차이점.

| | React | Astro |
|---|---|---|
| 스크립트 위치 | 컴포넌트 함수 안 | `---` 구분자 위 (frontmatter) |
| 실행 시점 | 브라우저 런타임 | **빌드 시 서버** (클라이언트에 JS가 없음) |
| Props 접근 | 함수 파라미터 | `Astro.props` |
| 상태(useState) | 사용 가능 | **없음** — 상태가 필요하면 React 섬을 쓴다 |
| return | JSX | `---` 아래 HTML 템플릿 |

**핵심**: `---` 안의 코드는 **빌드할 때 한 번만 실행**된다. `console.log`를 찍어도 브라우저 콘솔이 아니라 빌드 터미널에 나온다.

## 할 일

### 1. 첫 번째 컴포넌트 만들기

`src/components/` 디렉토리를 만들고 `PostCard.astro` 파일을 생성한다.

이 컴포넌트는 다음 props를 받는다.
- `title: string` — 글 제목
- `date: string` — 날짜 문자열 (예: `"2026-05-29"`)
- `description: string` — 짧은 설명

frontmatter에서 날짜를 한국어 형식으로 포맷하고, 템플릿에서 카드 형태의 HTML을 출력한다.

### 2. 페이지에서 컴포넌트 사용하기

`src/pages/index.astro`에서 `PostCard`를 import하고 더미 데이터로 2~3개를 렌더링한다.

```astro
---
import PostCard from '../components/PostCard.astro';
---

<PostCard title="첫 번째 글" date="2026-05-01" description="Astro를 시작했다." />
<PostCard title="두 번째 글" date="2026-05-15" description="컴포넌트를 만들어봤다." />
```

### 3. frontmatter에서 데이터 배열로 반복 렌더링

더미 데이터를 배열로 바꾸고 `.map()`으로 반복 렌더링한다.

```astro
---
import PostCard from '../components/PostCard.astro';

const posts = [
  { title: '첫 번째 글', date: '2026-05-01', description: 'Astro를 시작했다.' },
  { title: '두 번째 글', date: '2026-05-15', description: '컴포넌트를 만들어봤다.' },
];
---

{posts.map(post => (
  <PostCard title={post.title} date={post.date} description={post.description} />
))}
```

JSX와 거의 같다. 단, `key` prop은 Astro 정적 템플릿에서 필요 없다.

### 4. 빌드 시 실행되는 JS 확인하기

frontmatter 안에 `console.log('이건 어디서 나올까?')` 를 추가하고 `npm run dev`를 실행한다. 어디서 출력이 나오는지 확인한다.

## 검증 — 이게 됐다는 걸 어떻게 아는가

- [ ] `src/components/PostCard.astro`가 생성됐다.
- [ ] `http://localhost:4321`에서 카드가 2개 이상 렌더링된다.
- [ ] 날짜가 한국어 형식(예: `2026년 5월 1일`)으로 표시된다.
- [ ] 브라우저 개발자 도구 → Elements에서 `<script>` 태그가 없음을 확인한다 (PostCard는 정적 컴포넌트).
- [ ] `console.log`가 터미널(서버)에만 찍히고 브라우저 콘솔에는 없음을 확인한다.

## 막히면

- `Astro.props`에서 타입 에러가 나면: `interface Props`를 frontmatter 안에 정의했는지 확인.
- 컴포넌트가 렌더링되지 않으면: `import` 경로가 `../components/PostCard.astro`처럼 정확한지 확인.
- HTML이 이상하게 나오면: `.astro` 파일은 JSX가 아니라 HTML이라는 것을 기억 — `class`를 그대로 쓴다 (`className` 아님).
- 그래도 막히면 에러 메시지 전체를 가져와서 물어봐라.

## 더 깊이 (선택)

- [Astro 컴포넌트 공식 문서](https://docs.astro.build/ko/basics/astro-components/)
- [Astro vs JSX — 문법 차이 전체 목록](https://docs.astro.build/ko/reference/astro-syntax/)
```

- [ ] **Step 2: 커밋**

```bash
git add curriculum/01-astro-components.md
git commit -m "docs: 1단계 — Astro 컴포넌트 기초 가이드 작성"
```

---

## Task 5: curriculum/02-layouts-routing.md 작성

**Files:**
- Create: `curriculum/02-layouts-routing.md`

- [ ] **Step 1: 02-layouts-routing.md 작성**

파일 내용 전체 (아래):

```markdown
# 2단계: 레이아웃 & 라우팅

## 이 단계에서 배우는 것

- Astro의 파일 기반 라우팅 규칙
- 공통 레이아웃을 `Layout.astro`로 추출하는 방법
- `<slot />`으로 자식 콘텐츠를 주입하는 방법

## React(Next.js)와 무엇이 다른가

**라우팅:**

| | Next.js App Router | Astro |
|---|---|---|
| 디렉토리 | `app/about/page.tsx` | `src/pages/about.astro` |
| 동적 라우트 | `app/posts/[slug]/page.tsx` | `src/pages/posts/[slug].astro` |
| 레이아웃 | `layout.tsx` (자동 적용) | `Layout.astro` (수동으로 각 페이지에서 import) |

**`<slot />`과 `children`:**

```tsx
// React 레이아웃
export default function Layout({ children }: { children: React.ReactNode }) {
  return <div><nav>...</nav>{children}</div>;
}
```

```astro
---
// Layout.astro
---
<html>
  <head><title>내 블로그</title></head>
  <body>
    <nav>...</nav>
    <main>
      <slot />  <!-- children과 같은 역할 -->
    </main>
  </body>
</html>
```

핵심 차이점. Astro에서는 레이아웃이 자동으로 적용되지 않는다. 각 페이지에서 직접 import하고 감싸야 한다.

## 할 일

### 1. Layout.astro 만들기

`src/layouts/Layout.astro`를 만든다. 이 레이아웃은 다음을 포함한다.

- 기본 HTML 구조 (`<html>`, `<head>`, `<body>`)
- `<head>`에 `title` prop을 받아 `<title>` 태그에 넣기
- 상단 네비게이션 바 (홈 링크 하나면 충분)
- `<main>` 안에 `<slot />`

props 타입:
```typescript
interface Props {
  title: string;
}
```

### 2. index.astro에 레이아웃 적용하기

`src/pages/index.astro`를 수정해 Layout으로 감싼다.

```astro
---
import Layout from '../layouts/Layout.astro';
import PostCard from '../components/PostCard.astro';
// ... posts 배열
---

<Layout title="내 블로그">
  <h1>글 목록</h1>
  {posts.map(post => (
    <PostCard title={post.title} date={post.date} description={post.description} />
  ))}
</Layout>
```

### 3. about 페이지 추가하기

`src/pages/about.astro`를 만들어 Layout을 적용하고 간단한 자기소개를 넣는다. 네비게이션 바에 `/about` 링크도 추가한다.

### 4. 라우팅 확인하기

- `http://localhost:4321/` — 글 목록
- `http://localhost:4321/about` — 자기소개

아직 파일이 없는 경로(예: `/posts/hello`)로 가면 404 페이지가 뜨는지 확인한다.

### 5. (선택) Named Slot 사용해보기

레이아웃에 헤더와 푸터를 Named Slot으로 분리해보고 싶다면 공식 문서를 참고한다. 기본 `<slot />`만으로도 충분하므로 필수는 아니다.

## 검증 — 이게 됐다는 걸 어떻게 아는가

- [ ] `src/layouts/Layout.astro`가 생성됐다.
- [ ] `http://localhost:4321/`에서 네비게이션 바와 글 목록이 함께 보인다.
- [ ] `http://localhost:4321/about`에서 자기소개 페이지가 보인다.
- [ ] 두 페이지 모두 같은 레이아웃(네비게이션 포함)을 공유한다.
- [ ] 존재하지 않는 경로로 가면 Astro 기본 404 페이지가 뜬다.
- [ ] `<title>` 태그가 페이지마다 다르게 나온다 (브라우저 탭 이름 확인).

## 막히면

- `<slot />`에 아무것도 안 나오면: 페이지에서 `<Layout>` 태그로 컨텐츠를 **감쌌는지** 확인. `<Layout />` 으로 self-closing 하면 slot이 비어있다.
- `title` prop 타입 에러: `interface Props { title: string; }`를 Layout의 frontmatter에 정의했는지 확인.
- CSS가 적용 안 되면: 이 단계에선 스타일링을 최소화해도 된다. 7단계에서 본격적으로 다룬다.
- 그래도 막히면 에러 메시지 전체를 가져와서 물어봐라.

## 더 깊이 (선택)

- [Astro 레이아웃 공식 문서](https://docs.astro.build/ko/basics/layouts/)
- [Astro 라우팅 공식 문서](https://docs.astro.build/ko/guides/routing/)
- [Named Slots](https://docs.astro.build/ko/basics/astro-components/#named-slots)

---

## 2단계를 마쳤다면

`checklist.md`에서 0~2단계에 체크하고, Claude에게 "3단계 문서 주세요"라고 하면 된다.
```

- [ ] **Step 2: 커밋**

```bash
git add curriculum/02-layouts-routing.md
git commit -m "docs: 2단계 — 레이아웃 & 라우팅 가이드 작성"
```

---

## 자체 검토 (Spec Coverage)

| Spec 요구사항 | 대응 태스크 |
|---|---|
| checklist.md, context-notes.md 초기화 | Task 1 |
| curriculum/README.md — 전체 지도 | Task 2 |
| 0단계: 환경 준비 & 프로젝트 생성 | Task 3 |
| 1단계: Astro 컴포넌트 기초 | Task 4 |
| 2단계: 레이아웃 & 라우팅 | Task 5 |
| 3~8단계 문서 (진척 맞춰 작성) | 이 계획 범위 밖 — 사용자 진척 후 별도 세션 |
| React/Markdown 경험과의 대조 | 각 단계 문서 "React와 무엇이 다른가" 섹션 |
| 정답 코드 통째 X, 힌트 위주 | 각 "할 일" 섹션 방침 |
| 검증 체크포인트 | 각 "검증" 섹션 |

**Placeholder 스캔**: 없음. 모든 단계에 실제 코드와 명령 포함.

**Type consistency**: `interface Props { title: string; date: string; description: string; }` — Task 4와 Task 5에서 일관됨.
