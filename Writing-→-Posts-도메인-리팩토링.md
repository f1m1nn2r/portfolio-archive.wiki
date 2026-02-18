> Category: Refactoring  
> Status: ✅ Done

---

## 🧾 작업 메타데이터

| 항목 | 내용 |
|---|---|
| 관련 파일 | `src/app/admin/posts/**`, `src/hooks/posts/**`, `src/services/posts/**` |
| 작업 유형 | 가독성 향상, 중복 코드 제거 |
| 난이도 | 중 |
| 공수 | 중 |
| 작업일 | 2026-02-11 |
| 관련 PR | [#35](https://github.com/f1m1nn2r/portfolio-archive/pull/35) |

---


## 1. 현상 및 문제점 (AS-IS)

- 기존 writing이라는 명칭의 모듈이 posts와 같은 명확한 도메인 명칭이 아니었음
- `writing` 관련 파일들이 `src/app/admin/writing/`, `src/hooks/writing/`, `src/services/writing/` 
등 여러 위치에 분산되어 있어, 게시글 관리 기능의 응집도가 낮았음



## 2. 개선 방향 (TO-BE)

- 게시글 관리 도메인을 `writing`에서 `posts`로 명확히 변경하여 모듈의 역할을 분명히 함
- 게시글 편집 기능과 관련된 UI, 훅, 서비스 로직을 `posts` 도메인 내로 통합하여 관리 효율성을 높임
- `src/app/admin/posts/editor/` 디렉토리를 신설하여 게시글 편집 관련 컴포넌트들을 한 곳에 모으고, `usePostForm.ts` 훅을 통해 폼 관리 로직을 표준화함



## 3. 예상 영향 범위 (Side Effects)

- `writing` 관련 파일들이 삭제되고 `posts` 관련 파일들로 대체되었으므로, 기존 `writing` 모듈을 참조하는 모든 코드에서 오류가 발생할 수 있음
- 특히 `src/app/admin/writing/page.tsx`가 삭제됨에 따라 해당 경로를 사용하는 라우팅 설정이 변경되어야 함
- `useWritingForm.ts`, `services/writing/client.ts`, `services/writing/server.ts`가 삭제되었으므로, 해당 훅 및 서비스 함수를 사용하는 코드에서 수정이 필요



## 4. 결과 및 회고

- 게시글 관리 기능의 도메인 명칭이 `posts`로 일관되게 변경되어 코드 이해도가 향상되었음
- `posts` 도메인 내에서 관련 파일들이 더 구조화되고, 특히 `editor` 하위에 편집 관련 로직이 모여 응집력이 높아졌음
- 삭제된 `writing` 관련 파일들을 통해 불필요한 코드가 제거되어 전체 코드 베이스가 간결해졌음
