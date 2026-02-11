> Category: Refactoring  
> Status: ✅ Done

---

## 🧾 작업 메타데이터

| 항목 | 내용 |
|---|---|
| 관련 파일 | footer |
| 작업 유형 | 가독성 향상 |
| 난이도 | 하 |
| 공수 | 하 |
| 작업일 | 2026-02-04 |

---


## 1. 현상 및 문제점 (AS-IS)

- Footer 컴포넌트에서 직접 API 호출
    
    → 레이아웃 컴포넌트의 책임이 아니라고 판단
    
- 상수 데이터가 컴포넌트 파일 상단에 나열
    - 실제 렌더링 로직을 찾기 번거로움
    
    → 코드가 짧은 편이라도 상단에 길게 나열돼있으면 실제 렌더링 로직을 찾기 번거로움이 있다고 판단
    
- FooterLink가 Footer.tsx 내부에 선언
    - FooterLink가 현재 Footer.tsx 안에 선언돼있음. 코드가 짧은 편이라도 가독성을 해친다고 판단

### [수정 전 코드]
```
import Link from "next/link";

async function getProfileSettings() {
  const res = await fetch(
    `${process.env.NEXT_PUBLIC_API_URL}/api/profile-settings`,
    {
      cache: "no-store",
    },
  );
  return res.json();
}

type MainLink = {
  label: string;
  useProfileUrl: "resume_url" | "pdf_url" | "github_url";
  external?: boolean;
};

const MAIN_LINKS: MainLink[] = [
  { label: "이력서", useProfileUrl: "resume_url" },
  { label: "포트폴리오 PDF", useProfileUrl: "pdf_url" },
  { label: "깃허브", useProfileUrl: "github_url", external: true },
];

const DOCUMENT_LINKS = [
  {
    icon: "📄",
    label: "와이어 프레임",
    href: "https://www.figma.com/design/JG4gfkkbaCxxnanJaEfLti/2026-%EC%9D%B4%EB%A0%A5%EC%84%9C--%ED%8F%AC%ED%8A%B8%ED%8F%B4%EB%A6%AC%EC%98%A4?node-id=0-1&t=UxVLKsCl0Rhyn89e-1",
    external: true,
  },
  { icon: "📄", label: "백로그", href: "/backlog", external: false },
  {
    icon: "📄",
    label: "개인 대시보드",
    href: "/admin/profile-settings",
    external: false,
  },
] as const;

function FooterLink({
  href,
  children,
  external = false,
}: {
  href: string;
  children: React.ReactNode;
  external?: boolean;
}) {
  return (
    <Link
      href={href}
      {...(external && { target: "_blank", rel: "noopener noreferrer" })}
      className="flex items-center gap-2 text-base hover:opacity-70 transition-opacity"
    >
      {children}
    </Link>
  );
}

export default async function Footer() {
  const profile = await getProfileSettings();

  return (
    <footer className="w-full bg-black text-white py-20 px-10 md:px-20">
      <div className="max-w-7xl mx-auto flex flex-col md:flex-row justify-between gap-12">
        {/* 왼쪽 섹션 */}
        <div className="flex flex-col gap-10">
          {/* 연락처 및 주요 링크 */}
          <div className="flex flex-col gap-4">
            <h2 className="text-4xl md:text-5xl font-bold tracking-tighter break-all">
              {profile.email}
            </h2>
            {/* 연락처는... 생각해보니 너무 내 개인 정보라...
            <h2 className="text-4xl md:text-5xl font-bold tracking-tighter">
              {profile.phone}
            </h2> */}
            <div className="flex gap-6 mt-2">
              {MAIN_LINKS.map((link) => {
                const url = profile[link.useProfileUrl];

                return (
                  <FooterLink
                    key={link.label}
                    href={url || "#"}
                    external={link.external}
                  >
                    <span>▶</span> {link.label}
                  </FooterLink>
                );
              })}
            </div>
          </div>

          {/* 문서 링크 */}
          <nav className="w-full flex flex-col justify-end gap-3">
            {DOCUMENT_LINKS.map((link) => (
              <FooterLink
                key={link.label}
                href={link.href}
                external={link.external}
              >
                {link.icon} {link.label}
              </FooterLink>
            ))}
          </nav>
        </div>

        {/* 오른쪽 이메일 섹션 */}
        {/* <div className="flex items-start">
          <h2 className="text-4xl md:text-5xl font-bold tracking-tighter break-all">
            {profile.email}
          </h2>
        </div> */}
      </div>
    </footer>
  );
}

```


## 2. 개선 방향 (TO-BE)

- services/profile/server.ts의 서비스 함수 활용
    
    → 데이터 fetching 로직 재사용 및 관심사 분리
    
- footer/constants.ts로 상수 분리
    
    → 설정 데이터와 렌더링 로직 분리
    
- FooterLinkList.tsx 분리
    
    → profile 데이터를 받아 링크 목록 렌더링 전담
    
- FooterLink.tsx 컴포넌트 분리
    
    → 재사용 가능한 공통 링크 컴포넌트화

## 3. 예상 영향 범위 (Side Effects)

없음


## 4. 결과 및 회고

### [결과]

- Footer 컴포넌트의 책임이 명확해지고 코드 가독성 개선
- 상수 수정 시 constants.ts만 확인하면 되어 유지보수성 향상
- 구조 변경
```
footer/
├── index.tsx              # 메인 Footer (서버 컴포넌트, data fetching)
├── FooterLinkList.tsx     # 링크 리스트 렌더링 로직
├── FooterLink.tsx         # 재사용 Link 컴포넌트
├── constants.ts           # MAIN_LINKS, DOCUMENT_LINKS
└── types.ts               # MainLink 타입 등
```

- (아쉬운 점) 파일 수가 늘어나 처음엔 복잡해 보일 수 있으나, 장기적으로는 유지보수에 유리할 것으로 판단
