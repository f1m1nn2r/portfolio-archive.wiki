> Category: Refactoring  
Status: ✅ 완료

---

## 🧾 작업 메타데이터

| 항목 | 내용 |
| --- | --- |
| 주요 변경 영역 | `hooks/common` / `hooks/*` / `services/http` / `services/client` */* `features/admin/*` |
| 작업 유형 | 구조 리팩토링 (호출 책임 분리, 네트워크 규약 통일) |
| 난이도 | 상 |
| 공수 | 상 |
| 작업일 | 2026-02-18 |
| 관련 PR | [#49](https://github.com/f1m1nn2r/portfolio-archive/pull/49) |

---

# 1. 현상 및 문제점 (AS-IS)

- API 호출 주체가 이원화됨
- `useAppSWR`가 CRUD를 직접 수행하고, 일부 도메인 `client.ts`도 별도 CRUD를 가져 중복 발생
- 응답, 에러 처리, URL 처리 규약이 호출 지점마다 달라 유지보수 비용 증가

---

# 2. 개선 방향 (TO-BE)

- `src/services/http/*` 공통 HTTP 레이어 도입
- 역할 분리
- `useAppSWR`: 조회/캐시/재검증 전용(read-only)
- 도메인 `client.ts`: mutation(CRUD) + endpoint/DTO 매핑 담당
- 훅(`usePosts`, `useContact`, `useExperience` 등)은 도메인 mutation 호출 후 `mutate()`로 갱신

---

# 3. 예상 영향 범위 (Side Effects)

- `useAppSWR`를 사용하는 전 도메인 훅의 mutation 흐름
- `admin/backlog`, `admin/posts`, `admin/profile`, `categories`, `contact`, `experience`, `project` 영역
- 토스트/에러 처리 위치(훅 레벨) 정합성

---

# 4. 결과 및 회고

- 네트워크 저수준 규약(JSON/에러/base URL/언랩)이 `services/http`로 일원화됨
- `useAppSWR` 책임이 단순해져 재사용성과 예측 가능성 향상
- CRUD는 도메인 `client.ts`에 집중되어 중복 로직 감소
- 호출 책임이 명확해져 변경 영향 추적이 쉬워짐

---

# 5. 수정 전/후 코드

useAppSWR

```tsx
# 수정 전
const { data, mutate, createItem, updateItem, deleteItem } = useAppSWR(...)
await createItem(payload)

# 수정 후
const { data, mutate } = useAppSWR(...)
await createDomainApi(payload)
await mutate()
```

도메인 훅 (`useContact` 예시)

```tsx
# 수정 전 
const { deleteManyItems } = useAppSWR("/api/contact", getContacts)
await deleteManyItems(ids)

# 수정 후
const { mutate } = useAppSWR("/api/contact", getContacts)
await deleteContactsApi(ids)
await mutate()
```

도메인 클라이언트 `client.ts`

```tsx
# 수정 전
await fetch("/api/...", { method: "PATCH", ... })

# 수정 후
await http.patch("/api/...", { body: payload, unwrapData: true })
```

---