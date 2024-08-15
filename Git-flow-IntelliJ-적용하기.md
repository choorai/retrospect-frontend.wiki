# 개요
현재 가이드에서는 IntelliJ IDE에서 git flow를 적용하는 방법에 대해 설명합니다.<br>
아래 방법대로 진행하셔서 일관된 프로젝트 관리(PR/배포)를 하는 것이 목적입니다.

# 1. IntelliJ Git-flow setting
## 1.1) 로컬에 git flow 설치
MAC유저 대상으로 `git-flow-avh`를 설치해줍니다.
```bash
brew install git-flow-avh
```

## 1.2) IntelliJ plugin 설치
`Git Flow Integration Plus`플러그인을 설치해줍니다.

<img width="250" alt="image" src="https://github.com/user-attachments/assets/fdc059bf-fa50-4147-84eb-b8837d455ed6">




설치 후 `cmd + ,` 단축키로 `project setting` 탭에 접근하셔서 아래 사진과 동일하게 셋팅해줍니다.

<img width="680" alt="image" src="https://github.com/user-attachments/assets/dadc1e09-631c-4cf3-a045-5a14a8e77889">

- feature > keep local : 머지해도 나의 로컬환경에 feature 브랜치를 남기겠다는 옵션
- feature > keep remote : (자유) 머지해도 GitHub repo에 feature 브랜치를 남기겠다는 옵션
- feature > Do not fast-forward when merging, always create commit : (필수로 해주세요) 머지 시 merge commit을 만들겠다는 옵션
- feature > Push on finish feature : feature finish 할 때 자동으로 remote repo에 push하겠다는 옵션
- release > Push on finish release : release finish 할 때 자동으로 remote repo에 push하겠다는 옵션
- release > keep remote : (자유) 머지해도 GitHub repo에 release 브랜치를 남기겠다는 옵션