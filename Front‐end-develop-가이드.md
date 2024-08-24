# 개요
프론트엔드 개발을 할 때 현재 가이드를 보시며 일관성 있는 코드를 작성해주시면 감사하겠습니다.

<br>
<br>

# 가이드
## 1. 파일 및 디렉토리 네이밍
- directory : camel case 로 작성해주세요 ex) `retrospectSetting/`
- file name
  - page : pascal case ex) `RetropectSettingPage.tsx`
  - component : pascal case ex) `TimeSetting.tsx`
  - CSS : pascal case (+ `.module` postfix 추가) `TimeSetting.module.css`

## 2. directory 구조
프로젝트의 src directory 구조는 아래와 같습니다. 개발할 때 참고해주시면 감사하겠습니다. 
- `styles/` : CSS 파일
- `constants/` : 상수 선언 파일
- `types/` : 타입 선언 파일
- `components/` : 컴포넌트 파일
- `pages/` : 화면에 노출될 페이지 파일
- `routes/` : 라우팅 경로 선언 파일

```text
./src
├── App.css  // 사용 X
├── App.tsx  // Route 설정 존재.
├── components                      // 페이지의 구성요소 또는 공통 구성요소가 정의된 directory
│   └── main                        // 페이지 이름. ex) 메인페이지 == main
│       ├── MainNavBar.module.css   // 페이지를 구성하는 component의 CSS. 해당 component scoped에 국한된 CSS.
│       ├── MainNavBar.tsx          // 페이지를 구성하는 component 중 하나.
│       ├── MainSection.module.css
│       └── MainSection.tsx
├── index.css    // 전역적으로 적용되는 CSS
├── index.tsx    // App.tsx wrapper??
├── pages                    // 사용자에게 노출될 페이지 정의. 각 페이지의 실제 구성요소는 components/ 하위에 위치
│   ├── page.tsx             // `/` path로 접근 시 보이는 화면
│   ├── user                 // 유저관련 페이지들이 정의된 directory
│   │   ├── page.tsx         // 유저관련 root path로 접근 시 보여지는 페이지. ex path) `/user`
│   │   └── retrospects
│   │       └── page.tsx     // 유저의 회고 목록을 보여주는 페이지. ex path) `/user/retrospects`
...
│   └── re_hub_templates
│       └── page.tsx
├── routes                   // 각 화면이 노출될 url path가 정의된 directory
│   ├── HomeRoutes.tsx       // 메인 페이지의 url path 정의
│   ├── ...
│   └── index.tsx            // 각 정의된 url path를 모아놓은 곳
├── styles                   // CSS 파일을 모아놓은 곳
│   ├── re_hub_templates     // re_hub_template 컴포넌트들의 CSS 파일을 모아놓은 곳
│   ├── ...
│   └── index.tsx            // 각 정의된 url path를 모아놓은 곳
└── constants                // 상수 파일 모아놓은 곳
```