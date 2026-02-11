> Category: Refactoring  
> Status: ✅ Done

---

## 🧾 작업 메타데이터

| 항목 | 내용 |
|---|---|
| 주요 변경 영역 | `admin`, `hooks`, `providers` |
| 작업 유형 | 중복 코드 제거 |
| 난이도 | 하 |
| 공수 | 하 |
| 작업일 | 2026-02-11 |
| 관련 PR | [#31](/issues/31) |

---

## 1. 현상 및 문제점 (AS-IS)

- 권한 관련 훅 파일 `src/hooks/common/useAdminMode.ts`가 존재했고, 
동일 리팩토링 범위에서 `src/providers/AdminProvider.tsx`도 함께 수정 대상에 포함됨
- useAdminMode와 useAdmin를 혼용해서 권한 소스가 이중화되어 있었음
```
// useAdminMode.ts
import { useSession } from "next-auth/react";

export function useAdminMode() {
  const { data: session, status } = useSession();

  // 로그인한 유저의 role이 admin일 때
  const isMaster = session?.user?.role === "admin";

  // 로그인한 유저의 role이 observer일 때
  const isObserver = session?.user?.role === "observer";

  return {
    isMaster,
    isObserver,
    status, // 세션 로딩 상태 (authenticated, loading, unauthenticated)
    user: session?.user,
    session,
    // 기존 코드와의 호환성을 위해 남겨두되, 이제 사용하지는 않음
    adminPassword: "",
    setAdminPassword: () => {},
  };
}
```

```
// AdminProvider.tsx
const AdminContext = createContext<AdminContextType | undefined>(undefined);

export const AdminProvider = ({
  children,
}: {
  children: React.ReactNode;
}) => {
  const { data: session } = useSession();

  const value = useMemo(
    () => ({
      isMaster: session?.user?.role === "admin",
      isObserver: session?.user?.role === "observer",
    }),
    [session?.user?.role],
  );

  return (
    <AdminContext.Provider value={value}>
      {children}
    </AdminContext.Provider>
  );
};

export const useAdmin = () => {
  const context = useContext(AdminContext);
  if (!context) {
    throw new Error("useAdmin must be used within an AdminProvider");
  }
  return context;
};
```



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
