# 2단계: 레이아웃 & 라우팅

## 이 단계에서 배우는 것

- Astro의 파일 기반 라우팅 규칙
- 공통 레이아웃을 `Layout.astro`로 추출하는 방법
- `<slot />`으로 자식 콘텐츠를 주입하는 방법

## React(Next.js)와 무엇이 다른가

**라우팅 비교:**

|             | Next.js App Router          | Astro                                          |
| ----------- | --------------------------- | ---------------------------------------------- |
| 디렉토리    | `app/about/page.tsx`        | `src/pages/about.astro`                        |
| 동적 라우트 | `app/posts/[slug]/page.tsx` | `src/pages/posts/[slug].astro`                 |
| 레이아웃    | `layout.tsx` (자동 적용)    | `Layout.astro` (수동으로 각 페이지에서 import) |

**`<slot />`과 `children` 비교:**

React 레이아웃:

```tsx
export default function Layout({ children }: { children: React.ReactNode }) {
  return (
    <div>
      <nav>...</nav>
      {children}
    </div>
  );
}
```

Astro 레이아웃:

```astro
---
// Layout.astro
---
<html>
  <head><title>내 블로그</title></head>
  <body>
    <nav>...</nav>
    <main>
      <slot />
    </main>
  </body>
</html>
```

핵심 차이점. Astro에서는 레이아웃이 자동으로 적용되지 않는다. 각 페이지에서 직접 import하고 감싸야 한다. `<slot />`은 React의 `children`과 같은 역할을 한다.

## 할 일

### 1. Layout.astro 만들기

`src/layouts/Layout.astro`를 만든다. 이 레이아웃은 다음을 포함한다.

- 기본 HTML 구조 (`<html>`, `<head>`, `<body>`)
- `<head>`에 `title` prop을 받아 `<title>` 태그에 넣기
- 상단 네비게이션 바 (홈 링크 하나면 충분)
- `<main>` 안에 `<slot />`

props 타입 힌트:

```typescript
interface Props {
  title: string;
}
```

### 2. index.astro에 레이아웃 적용하기

`src/pages/index.astro`를 수정해 Layout으로 감싼다.

힌트:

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

- [x] `src/layouts/Layout.astro`가 생성됐다.
- [x] `http://localhost:4321/`에서 네비게이션 바와 글 목록이 함께 보인다.
- [x] `http://localhost:4321/about`에서 자기소개 페이지가 보인다.
- [x] 두 페이지 모두 같은 레이아웃(네비게이션 포함)을 공유한다.
- [x] 존재하지 않는 경로로 가면 Astro 기본 404 페이지가 뜬다.
- [x] `<title>` 태그가 페이지마다 다르게 나온다 (브라우저 탭 이름 확인).

## 막히면

- `<slot />`에 아무것도 안 나오면: 페이지에서 `<Layout>` 태그로 콘텐츠를 **감쌌는지** 확인. `<Layout />` 으로 self-closing 하면 slot이 비어있다.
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
