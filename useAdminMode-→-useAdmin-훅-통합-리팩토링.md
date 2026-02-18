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
| 관련 PR | [#35](https://github.com/f1m1nn2r/portfolio-archive/pull/35) |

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

- `hooks/common`의 권한 훅 파일 삭제(`src/hooks/common/useAdminMode.ts`)와 `providers` 영역 파일 수정(`src/providers/AdminProvider.tsx`, `src/providers/AuthContext.tsx`)을 통해 권한 접근 경로를 `providers` 중심으로 재배치
- `admin` 페이지/레이아웃/공통 컴포넌트와 `hooks` 도메인 파일을 동시에 수정하여 권한 참조 지점을 한 축으로 정렬

## 3. 예상 영향 범위 (Side Effects)

- 관리자 라우트/레이아웃: `src/app/admin/layout.tsx`, `src/app/admin/backlog/page.tsx`
- 메인 backlog 클라이언트: `src/app/(main)/backlog/BacklogClient.tsx`
- 관리자 공통 UI: `src/components/admin/layout/AdminPageLayout.tsx`, `src/components/admin/common/AdminAuthGuard.tsx`
- 도메인 훅: `src/hooks/categories/useCategories.ts`, `src/hooks/posts/usePostForm.ts`, `src/hooks/project/useProjectManagement.ts`
- 권한 Provider 계층: `src/providers/AdminProvider.tsx`, `src/providers/AuthContext.tsx`

## 4. 결과 및 회고

- 권한 소스 단일화로 판단 기준이 명확해짐
  - 관리자 권한 판정이 AdminProvider → useAdmin() 한 경로로 통합됨
  - 페이지·컴포넌트별로 상이하던 권한 기준이 제거됨
