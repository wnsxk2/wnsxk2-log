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
