# 3단계: Content Collections로 글 관리

## 이 단계에서 배우는 것

- Astro Content Collections의 개념과 왜 사용하는지
- `src/content.config.ts`와 Zod 스키마로 frontmatter를 타입 안전하게 정의하는 방법
- Markdown 파일을 컬렉션에 등록하고 불러오는 방법

## 기존 방식과 무엇이 다른가

1~2단계에서는 posts 데이터를 `index.astro` frontmatter 안에 직접 배열로 썼다. 실제 블로그에서는 글이 수십, 수백 개가 된다. Content Collections는 그 글들을 `src/content/` 디렉토리의 Markdown 파일로 관리하고, 스키마를 통해 frontmatter의 타입을 빌드 시 검증해 주는 Astro 고유 기능이다.

**핵심 장점 비교:**

| | 직접 배열 (1~2단계) | Content Collections |
|---|---|---|
| 글 저장 위치 | `.astro` 파일 안 | `src/content/blog/*.md` |
| 타입 검증 | 없음 (런타임 에러) | Zod 스키마로 빌드 시 검증 |
| 글 추가 방법 | 배열에 직접 추가 | `.md` 파일 하나 추가 |
| TypeScript 자동완성 | 없음 | frontmatter 필드 전체 |

React의 경험과 연결하면 — Zod 스키마는 `zod`로 API 응답을 검증하는 것과 동일한 개념이다. 차이는 그 대상이 `.md` 파일의 frontmatter라는 것.

## 할 일

### 1. 콘텐츠 컬렉션 설정 파일 만들기

> **Astro v5+ 주의**: 설정 파일 위치와 구조가 이전 버전과 다르다.

`src/content.config.ts`(src 바로 아래, content 디렉토리 안이 아님)를 만들고 `blog` 컬렉션의 스키마를 정의한다.

힌트 — 스키마가 가져야 할 필드:
- `title: z.string()` — 글 제목
- `date: z.date()` — 날짜 (string이 아니라 `Date` 타입)
- `description: z.string()` — 짧은 설명
- `tags: z.array(z.string()).optional()` — 태그 배열 (선택)

v5+에서는 `defineCollection`은 `astro:content`에서, `z`는 `zod`에서 가져온다. 그리고 `loader`를 반드시 지정해야 한다.

```typescript
import { defineCollection } from 'astro:content';
import { glob } from 'astro/loaders';
import { z } from 'zod';

const blog = defineCollection({
  loader: glob({ pattern: '**/*.md', base: './src/content/blog' }),
  schema: z.object({
    // 위 필드들을 여기 채운다
  }),
});

export const collections = { blog };
```

`glob` loader는 `./src/content/blog/` 안의 모든 `.md` 파일을 자동으로 찾아준다.

### 2. 샘플 글 파일 만들기

`src/content/blog/` 디렉토리를 만들고 `.md` 파일을 2~3개 작성한다.

각 파일의 frontmatter 형식:

```markdown
---
title: "첫 번째 글 제목"
date: 2026-05-01
description: "이 글에 대한 짧은 설명"
tags: ["astro", "블로그"]
---

본문 내용을 여기에 작성한다.

Markdown 문법이 그대로 동작한다.
```

파일명이 나중에 `post.id`가 된다. `hello-world.md` → id: `"hello-world.md"` (4단계에서 URL로 변환한다).

### 3. index.astro에서 컬렉션 불러오기

`src/pages/index.astro`의 frontmatter에서 `getCollection`으로 글 목록을 불러와 기존 더미 배열을 교체한다.

```typescript
import { getCollection } from 'astro:content';

const posts = await getCollection('blog');
```

`getCollection`은 `async`이므로 `await`가 필요하다. Astro frontmatter에서 top-level `await`가 허용된다.

불러온 `posts`의 각 항목 구조 (v5+):

```typescript
{
  id: string;        // 파일명 기반 (예: "hello-world.md")
  data: {            // content.config.ts에서 정의한 스키마 필드들
    title: string;
    date: Date;
    description: string;
    tags?: string[];
  };
  body: string;      // Markdown 본문 (raw)
}
```

> v4 이하의 `post.slug`는 v5+에서 `post.id`로 바뀌었다. `slug` 프로퍼티는 더 이상 없다.

`PostCard`에 넘길 때는 `post.data.title`, `post.data.date` 형식으로 접근한다.

### 4. 날짜 정렬

최신 글이 먼저 오도록 날짜 내림차순으로 정렬한다.

힌트:

```typescript
const posts = (await getCollection('blog')).sort(
  (a, b) => b.data.date.valueOf() - a.data.date.valueOf()
);
```

### 5. PostCard의 date prop 타입 조정

`post.data.date`는 이제 `string`이 아니라 `Date` 객체다. `PostCard.astro`의 props 타입을 `date: Date`로 바꾸고, `toLocaleDateString`이 `Date`에 바로 호출되도록 수정한다.

## 검증 — 이게 됐다는 걸 어떻게 아는가

- [ ] `src/content.config.ts`에 `blog` 컬렉션 스키마가 정의됐다 (`src/content/config.ts`가 아님에 주의).
- [ ] `src/content/blog/` 안에 `.md` 파일이 2개 이상 있다.
- [ ] `http://localhost:4321/`에서 컬렉션에서 불러온 글 목록이 보인다.
- [ ] frontmatter에 필수 필드(`title`, `date`)를 빠뜨린 파일을 만들면 `npm run dev` 터미널에 타입 에러가 뜬다 (Zod 검증 확인).
- [ ] 글이 최신 날짜 순으로 정렬된다.
- [ ] TypeScript에서 `post.data.title`에 자동완성이 동작한다 (VS Code 확인).

## 막히면

- `LegacyContentConfigError`: `src/content/config.ts`가 아니라 `src/content.config.ts`에 파일을 만들었는지 확인. `loader`도 빠뜨리지 않았는지 확인.
- `getCollection('blog')`가 빈 배열: `src/content.config.ts`에서 컬렉션 이름이 `blog`로 일치하는지, 글 파일이 `src/content/blog/` 안에 있는지 확인.
- `date` 필드 파싱 에러: `date: 2026-05-01`을 따옴표 없이 쓰면 Astro가 `Date` 객체로 자동 파싱한다. 따옴표로 감싸면 string으로 인식해서 Zod 에러가 난다.
- `PostCard`에 Date 타입 전달 에러: `PostCard.astro`의 `interface Props`에서 `date: string`을 `date: Date`로 바꿨는지 확인.
- 그래도 막히면 에러 메시지 전체를 가져와서 물어봐라.

## 더 깊이 (선택)

- [Astro Content Collections 공식 문서](https://docs.astro.build/ko/guides/content-collections/)
- [Zod 스키마 레퍼런스](https://zod.dev/)
- [getCollection API](https://docs.astro.build/ko/reference/modules/astro-content/#getcollection)

---

## 3단계를 마쳤다면

`checklist.md`에서 3단계에 체크하고, "4단계 문서 주세요"라고 하면 된다.
