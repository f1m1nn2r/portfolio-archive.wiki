### 프로젝트 전체 구조 

```mermaid
flowchart TB
  subgraph P["Presentation Layer"]
    APP["src/app<br/>페이지/라우팅"]
    COMP["src/components<br/>UI 컴포넌트"]
    HOOK["src/hooks<br/>화면 로직"]
    PROV["src/providers · src/store<br/>세션/권한/전역상태"]
  end

  subgraph A["Application Layer"]
    API["src/app/api<br/>HTTP 엔드포인트"]
  end

  subgraph D["Domain Service Layer"]
    SVC["src/services/*<br/>backlog, post, project, ...<br/>client.ts / server.ts"]
  end

  subgraph I["Infrastructure/Core Layer"]
    AUTH["src/auth.ts<br/>NextAuth"]
    SUPA["src/lib/supabase/*<br/>browser/server/admin client"]
    CORE["src/lib/*, src/utils/*, src/types/*<br/>constants, util, schema, types"]
  end

  DB[(Supabase DB/Storage)]

  P --> A
  A --> D
  D --> I
  A --> AUTH
  I --> DB

```


### 실제 동작 흐름

```mermaid
sequenceDiagram
  participant U as Browser(User)
  participant PG as src/app Page
  participant UI as src/components + src/hooks
  participant CS as src/services/*/client.ts
  participant API as src/app/api/*/route.ts
  participant AU as src/auth.ts (NextAuth)
  participant SS as src/services/*/server.ts
  participant SP as src/lib/supabase/*
  participant DB as Supabase DB/Storage

  U->>PG: 페이지 진입
  PG->>UI: 화면 렌더/이벤트
  UI->>CS: 데이터 요청 호출
  CS->>API: fetch(/api/*)
  API->>AU: 세션/권한 확인 (필요 시)
  API->>SS: 도메인 로직 실행
  SS->>SP: DB/스토리지 접근
  SP->>DB: Query / Insert / Update / Delete
  DB-->>SP: 결과 반환
  SP-->>SS: 데이터 반환
  SS-->>API: 응답 데이터
  API-->>CS: JSON 응답
  CS-->>UI: 상태 갱신(SWR/mutate)
  UI-->>U: 최종 화면 반영

```