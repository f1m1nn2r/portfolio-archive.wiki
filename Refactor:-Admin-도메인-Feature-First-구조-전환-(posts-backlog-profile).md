> Category: Refactoring  
Status: ✅ Done (1차)

---

## 🧾 작업 메타데이터

| 항목 | 내용 |
| --- | --- |
| 주요 변경 영역 | `src/app/admin`, `src/app/api,` `src/app/(main)`, `src/features`, `src/components`, `src/hooks`, `src/services`, `src/types` |
| 작업 유형 | 구조 개선 / 가독성 향상 / 모듈 응집도 개선 |
| 난이도 | 상 |
| 공수 | 상 |
| 작업일 | 2026-02-16 |
| 관련 PR | [#42](https://github.com/f1m1nn2r/portfolio-archive/pull/42) |

---

# 1. 현상 및 문제점 (AS-IS)

- backlog, posts, profile-settings 도메인 로직이 components, hooks, services, types 등 역할 기반 디렉토리에 분산되어 있었음
- 예: 게시글 기능 수정 시 components/admin/post, hooks/posts, services/post, types/*/post를 모두 오가야 했음
- 이 구조는 기능 단위 응집도를 낮추고, 변경 영향 범위를 넓혀 유지보수 비용을 증가시키는 문제가 있었음

---

# 2. 개선 방향 (TO-BE)

- src/features 기반 **Feature-first(도메인 중심) 구조**를 도입
- 1차 대상 도메인(`posts`, `backlog`, `profile-settings`)별로 `ui/hooks/api/model`을 묶어 관리하도록 재배치
- `app` 레이어는 feature의 public entry(`index.ts`, `server.ts`)를 통해 참조하도록 정리
- API route는 thin-wrapper(요청/권한/응답)로 유지하고, 비즈니스 로직은 feature 서버 계층으로 이동

---

# 3. 예상 영향 범위 (Side Effects)

- 페이지 컴포넌트(`src/app/admin/*`, `src/app/(main)/*`)의 import 경로가 feature entry 기준으로 변경되었음
- API 라우트(src/app/api/*)는 feature 서버 함수를 호출하도록 변경
- 기존 전역 타입 참조 일부를 정리하고, 도메인 전용 타입은 feature 내부로 이동/통합
- 구조 변경으로 파일 경로가 크게 바뀌어 기존 브랜치와 충돌 가능성이 있음

---

# 4. 결과 및 회고

- 어드민 핵심 도메인(`posts`, `backlog`, `profile-settings`)을 기능 단위로 탐색 가능한 구조로 정리
- 기능 수정 시 변경 파일이 feature 폴더에 집중되어 코드 추적이 좋아짐
- 이후 남은 도메인도 동일한 규칙으로 점진 마이그레이션할 수 있는 기준 마련

---

## **📌 후속 작업**

- 남은 어드민 도메인(예: `contacts`, `experience`, `projects`, `categories`)을 동일한 패턴으로 순차 전환
- feature 외부 deep import 금지 규칙(ESLint 등) 도입 검토
- 공통 모듈 승격 기준 문서화(2개 이상 feature 재사용 시)