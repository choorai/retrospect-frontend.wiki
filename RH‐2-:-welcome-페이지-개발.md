# 개요
React를 처음 접하면서 best practice를 매번 찾으며 진행할 필요가 존재.

따라서 초반까지는 각 과제를 어떻게 진행했는지에 대한 기록을 간략히 남김으로써 얻은 지식을 팀원들과 공유 및 나중에 히스토리를 파악하기 위해 현재 과제 위키를 작성하는 바입니다.

# 구현
현재 메인 페이지 개발 작업을 진행하기 위해 필요한 내용은 아래 3가지 정도가 있습니다. 아래 3가지 사항을 하나씩 best practice를 찾아가며 적용할 예정입니다.

1. Routing하는 방법
2. 적절한 project directory 구조
3. welcome 페이지 작성법

## 1. Routing 하는 방법
[참고한 블로그 글](https://medium.com/@aysunitai/mastering-react-routing-a-comprehensive-guide-86d5ad0d5df)

React 프레임워크 자체에서는 기본적인 내장 route 기능이 없다고 합니다. 따라서 주로 사용되는 의존성은 [`react-router-dom`](https://reactrouter.com/en/main/start/tutorial) 패키지라고 합니다.
