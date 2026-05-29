# 4단계: 글 목록 & 상세 페이지

## 이 단계에서 배우는 것

- 동적 라우트 `[slug].astro`로 글마다 개별 URL을 생성하는 방법
- `getStaticPaths`로 빌드 시 생성할 경로 목록을 Astro에 알려주는 방법
- Markdown 본문을 컴포넌트로 렌더링하는 방법

## Next.js와 무엇이 다른가

**동적 라우트 비교:**

| | Next.js App Router | Astro |
|---|---|---|
| 파일 위치 | `app/posts/[slug]/page.tsx` | `src/pages/posts/[slug].astro` |
| 경로 목록 제공 | `generateStaticParams()` | `getStaticPaths()` |
| 본문 렌더링 | MDX 컴포넌트 직접 | `<Content />` 컴포넌트 |

**핵심**: Next.js의 `generateStaticParams`와 Astro의 `getStaticPaths`는 역할이 같다. 빌드 시 "이 URL들을 미리 만들어라"고 알려주는 함수다. Astro는 정적 사이트가 기본이므로 동적 라우트에는 반드시 `getStaticPaths`가 필요하다.

## 할 일

### 1. 동적 라우트 파일 만들기

`src/pages/posts/[slug].astro`를 만든다. 파일명의 `[slug]`가 URL 파라미터가 된다.

### 2. getStaticPaths 구현하기

이 함수에서 컬렉션의 모든 글을 불러와 각각의 URL 파라미터와 데이터를 반환한다.

힌트:

```astro
---
import { getCollection } from 'astro:content';
import Layout from '../../layouts/Layout.astro';

export async function getStaticPaths() {
  const posts = await getCollection('blog');
  return posts.map(post => ({
    params: { slug: post.id.replace(/\.md$/, '') },  // "hello-world.md" → "hello-world"
    props: { post },
  }));
}

const { post } = Astro.props;
---
```

`params.slug`가 URL이 되고, `props`에 담은 데이터는 `Astro.props`로 받는다.

### 3. Markdown 본문 렌더링하기

Astro v5+에서는 `render()` 함수로 본문을 렌더링한다.

힌트:

```astro
---
import { render } from 'astro:content';

const { Content } = await render(post);
---

<Layout title={post.data.title}>
  <article>
    <h1>{post.data.title}</h1>
    <time>{post.data.date.toLocaleDateString('ko-KR')}</time>
    <Content />
  </article>
</Layout>
```

`<Content />`를 놓은 자리에 Markdown 본문이 HTML로 변환되어 들어간다.

### 4. 글 목록에서 상세 페이지로 링크 연결하기

`PostCard.astro`에 링크를 추가한다. URL은 `slug`(파일명에서 `.md`를 뺀 것)로 만든다.

힌트 — `index.astro`에서 PostCard에 slug를 넘기는 방법:

```astro
{posts.map(post => (
  <PostCard
    title={post.data.title}
    date={post.data.date}
    description={post.data.description}
    slug={post.id.replace(/\.md$/, '')}
  />
))}
```

`PostCard.astro`에서 `slug` prop을 받아 `<a href={`/posts/${slug}`}>` 형태로 감싼다.

### 5. 빌드로 전체 확인하기

개발 서버에서만 확인하지 말고 실제 빌드도 한 번 돌려본다.

```bash
npm run build
```

오류 없이 완료되면 `dist/` 폴더 안에 각 글의 HTML 파일이 생성된 것을 확인한다.

## 검증 — 이게 됐다는 걸 어떻게 아는가

- [ ] `http://localhost:4321/posts/hello-world` 같은 URL에서 글 상세 페이지가 뜬다.
- [ ] 글 목록의 각 카드를 클릭하면 해당 글 상세 페이지로 이동한다.
- [ ] 상세 페이지에서 Markdown 본문이 렌더링된다 (헤딩, 굵게, 코드블록 등).
- [ ] 존재하지 않는 slug로 접근하면 404가 뜬다.
- [ ] `npm run build`가 오류 없이 완료된다.
- [ ] `dist/posts/` 안에 글마다 디렉토리와 `index.html`이 생성됐다.

## 막히면

- `getStaticPaths` 없이 동적 라우트를 쓰면 빌드 에러가 난다: Astro는 정적 사이트가 기본이라 경로 목록이 반드시 필요하다.
- `post.slug`를 쓰면 `undefined`가 나온다: v5+에서는 `post.id`를 사용한다. `post.id`에는 `.md` 확장자가 붙어 있으므로 `.replace(/\.md$/, '')`로 제거한다.
- `render is not a function` 에러: `render`를 `astro:content`에서 import했는지 확인. v4 이하의 `post.render()` 메서드 방식은 v5+에서 동작하지 않는다.
- `<Content />`가 빈 화면: `render(post)`의 반환값을 구조분해해서 `Content`를 꺼냈는지 확인 (`const { Content } = await render(post)`).
- 그래도 막히면 에러 메시지 전체를 가져와서 물어봐라.

## 더 깊이 (선택)

- [Astro 동적 라우트 공식 문서](https://docs.astro.build/ko/guides/routing/#동적-경로)
- [getStaticPaths API](https://docs.astro.build/ko/reference/routing-reference/#getstaticpaths)
- [render() API (v5+)](https://docs.astro.build/ko/reference/modules/astro-content/#render)

---

## 4단계를 마쳤다면

`docs/checklist.md`에서 4단계에 체크하고, "5단계 문서 주세요"라고 하면 된다.
