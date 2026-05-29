# 1단계: Astro 컴포넌트 기초

## 이 단계에서 배우는 것

- `.astro` 파일의 구조 (frontmatter 스크립트 + 템플릿)
- Astro 컴포넌트를 만들고 props를 전달하는 방법
- 빌드 시 서버에서만 실행되는 JS와 클라이언트 JS의 차이

## React와 무엇이 다른가

**문법 비교 — React 컴포넌트 (Card.tsx):**

```tsx
interface Props {
  title: string;
  date: string;
}

export default function Card({ title, date }: Props) {
  const formatted = new Date(date).toLocaleDateString('ko-KR');
  return (
    <div>
      <h2>{title}</h2>
      <time>{formatted}</time>
    </div>
  );
}
```

**같은 역할의 Astro 컴포넌트 (Card.astro):**

```astro
---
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

|                | React            | Astro                                      |
| -------------- | ---------------- | ------------------------------------------ |
| 스크립트 위치  | 컴포넌트 함수 안 | `---` 구분자 위 (frontmatter)              |
| 실행 시점      | 브라우저 런타임  | **빌드 시 서버** (클라이언트에 JS가 없음)  |
| Props 접근     | 함수 파라미터    | `Astro.props`                              |
| 상태(useState) | 사용 가능        | **없음** — 상태가 필요하면 React 섬을 쓴다 |
| return         | JSX              | `---` 아래 HTML 템플릿                     |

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

힌트:

```astro
---
import PostCard from '../components/PostCard.astro';
---

<PostCard title="첫 번째 글" date="2026-05-01" description="Astro를 시작했다." />
<PostCard title="두 번째 글" date="2026-05-15" description="컴포넌트를 만들어봤다." />
```

### 3. frontmatter에서 데이터 배열로 반복 렌더링

더미 데이터를 배열로 바꾸고 `.map()`으로 반복 렌더링한다.

힌트:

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

- [x] `src/components/PostCard.astro`가 생성됐다.
- [x] `http://localhost:4321`에서 카드가 2개 이상 렌더링된다.
- [x] 날짜가 한국어 형식(예: `2026년 5월 1일`)으로 표시된다.
- [x] 브라우저 개발자 도구 → Elements에서 `<script>` 태그가 없음을 확인한다 (PostCard는 정적 컴포넌트).
- [x] `console.log`가 터미널(서버)에만 찍히고 브라우저 콘솔에는 없음을 확인한다.

## 막히면

- `Astro.props`에서 타입 에러가 나면: `interface Props`를 frontmatter 안에 정의했는지 확인.
- 컴포넌트가 렌더링되지 않으면: `import` 경로가 `../components/PostCard.astro`처럼 정확한지 확인.
- HTML이 이상하게 나오면: `.astro` 파일은 JSX가 아니라 HTML이라는 것을 기억 — `class`를 그대로 쓴다 (`className` 아님).
- 그래도 막히면 에러 메시지 전체를 가져와서 물어봐라.

## 더 깊이 (선택)

- [Astro 컴포넌트 공식 문서](https://docs.astro.build/ko/basics/astro-components/)
- [Astro vs JSX — 문법 차이 전체 목록](https://docs.astro.build/ko/reference/astro-syntax/)
