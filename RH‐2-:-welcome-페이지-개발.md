# 개요
React를 처음 접하면서 best practice를 매번 찾으며 진행할 필요가 존재.

따라서 초반까지는 각 과제를 어떻게 진행했는지에 대한 기록을 간략히 남김으로써 얻은 지식을 팀원들과 공유 및 나중에 히스토리를 파악하기 위해 현재 과제 위키를 작성하는 바입니다.

# 구현
현재 메인 페이지 개발 작업을 진행하기 위해 필요한 내용은 아래 3가지 정도가 있습니다. 아래 3가지 사항을 하나씩 best practice를 찾아가며 적용할 예정입니다.

1. Routing하는 방법
2. 적절한 project directory 구조
3. welcome 페이지 작성법

<br>
<br>

## 1. Routing 하는 방법
[참고한 블로그 글](https://medium.com/@aysunitai/mastering-react-routing-a-comprehensive-guide-86d5ad0d5df)

React 프레임워크 자체에서는 기본적인 내장 route 기능이 없다고 합니다. 따라서 주로 사용되는 의존성은 [`react-router-dom`](https://reactrouter.com/en/main/start/tutorial) 패키지라고 합니다.

`App.tsx`에서 정의해서 사용하면 아래와 같은 코드가 완성됩니다.
```javascript
import React from 'react';
import { BrowserRouter as Router, Routes, Route } from 'react-router-dom';
import './App.css';
import HomePage from './pages/page';
import CustomerSupportPage from './pages/customer_support/page';
import OurStoryPage from './pages/our_story/page';
import MainServicePage from './pages/main_service/page';
import ReHubTemplatesPage from './pages/re_hub_templates/page';

const App: React.FC = () => {
  return (
    <Router>
      <Routes>
        <Route path="/" element={<HomePage />} />
        <Route path="/main-service" element={<MainServicePage />} />
        <Route path="/rehub-templates" element={<ReHubTemplatesPage />} />
        <Route path="/our-story" element={<OurStoryPage />} />
        <Route path="/customer-support" element={<CustomerSupportPage />} />
      </Routes>
    </Router>
  );
};

export default App;
```

<br>
<br>

그러나 위 방식으로는 route 관리가 어려울 것이 염려되어서 모듈화하기로 했습니다.

[모듈화 참고 자료](https://stackoverflow.com/questions/65425884/react-router-v6-error-useroutes-may-be-used-only-in-the-context-of-a-route)

모듈화 후 코드
```javascript
import React from 'react';
import { BrowserRouter as Router, useRoutes } from 'react-router-dom';
import './App.css';
import routes from './routes';

const App: React.FC = () => {
  return useRoutes(routes);
};

// App에서는 Router를 사용할 수가 없어서 wrapper 객체를 만들어서 사용
const AppWrapper: React.FC = () => {
  return (
    <Router>
      <App />
    </Router>
  );
};

export default AppWrapper;
```

```javascript
import { RouteObject } from 'react-router-dom';
import homeRoutes from './HomeRoutes';
import mainServiceRoutes from './MainServiceRoutes';
import reHubTemplateRoutes from './ReHubTemplatesRoutes';
import ourStoryRoutes from './OurStoryRoutes';
import customerSupportRoutes from './CustomerSupportRoutes';

const routes: RouteObject[] = [
  ...homeRoutes,
  ...mainServiceRoutes,
  ...reHubTemplateRoutes,
  ...ourStoryRoutes,
  ...customerSupportRoutes,
];

export default routes;
```

<br>
<br>

## 2. 원하는 폰트 적용
이번에 적용해야할 폰트는 2개.
- 한글 : 구름 산스 ([링크](https://goorm-sans.goorm.io/))
- 영어 : Manrope ([링크](https://fonts.google.com/selection/embed))

<br>
<br>

## 3. `*.module.css` 적용
CSS 스타일을 각 페이지 component별 적용을 위해서, `*.module.css` 방식으로 스타일을 import 하도록 하는 구조를 채택해봤음.

=> CSS의 스코프를 각 컴포넌트에 한정시킬 수 있음.

- [CSS module 방식 선언](https://velog.io/@hoonnn/React-CSS%EC%97%90-%EB%8C%80%ED%95%9C-%EC%8B%AC%EC%98%A4%ED%95%9C-%EA%B3%A0%EC%B0%B0#--%EB%AA%A8%EB%93%88-css-css-modules-%EB%B0%A9%EC%8B%9D)
- [TypeScript에서 `*.module.css` import type error 발생할 경우 해결](https://stackoverflow.com/questions/69056475/cannot-find-module-module-css-or-its-corresponding-type-declarations)