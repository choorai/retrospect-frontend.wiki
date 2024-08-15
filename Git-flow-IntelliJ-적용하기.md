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

## 1.3) IntelliJ git flow init
먼저 `init repo`를 해줍니다. 

<img width="593" alt="image" src="https://github.com/user-attachments/assets/26c479a3-d15f-4229-b605-ccdb8b853e2f">

프로젝트에서 `main`이 실환경 릴리즈용 브랜치이기에 셋팅해주시면 됩니다.

<img width="473" alt="image" src="https://github.com/user-attachments/assets/593ecb92-581b-470c-9df3-6169d5a364cd">

셋팅하게되면 아래와 같은 결과가 보입니다.

<img width="180" alt="image" src="https://github.com/user-attachments/assets/1ed35c9a-ba54-4dae-bd00-b5933cf32ee8">

# 2. Git Flow 사용법
## 2.1 새로운 기능을 개발할 때

구현할 기능에 대응되는 티켓을 확인합니다.

![image](https://github.com/user-attachments/assets/a2713dce-7135-47d5-aa0e-6fa9206634f5)


이후 IntelliJ `feature start` 를 클릭합니다.

![image](https://github.com/user-attachments/assets/1af9992e-6e6d-495c-ad88-22efff3e89a6)


브랜치 이름은 다음과 같은 형식으로 만들어줍니다.
```text
RH-{Jira Number}_{task description}
```

![image](https://github.com/user-attachments/assets/7c668b4c-1034-4af2-b138-870fa13d4f55)


정상적으로 브랜치가 생성된 것을 확인하실 수 있습니다.

![image](https://github.com/user-attachments/assets/0244d9c2-c160-4fa6-9205-d2b2daade62d)

## 2.2 리뷰가 완료됐을 때
리뷰가 완료되면, IntelliJ에서 `finish feature`를 클릭해줍니다. 이와 같은 과정을 거치면 `develop`브랜치에 feature 브랜치가 merge 됩니다.

![image](https://github.com/user-attachments/assets/5fce4182-dc1c-4a85-8c51-3a6522dc461c)

## 2.3 Release 할 때
기본적으로 `main` 브랜치에 merge된 이후 실환경에 반영이 될 것입니다.

release 브랜치 생성을 위해서 아래 `Start Release`를 클릭해주세요. 브랜치명은 배포할 앱의 버전을 기입합니다. (버전은 다 같이 논의)

![image](https://github.com/user-attachments/assets/04800e97-620a-417c-a9ba-967d83084c48)

![image](https://github.com/user-attachments/assets/81fb3052-55d1-44c4-bfbc-28f5118f10d8)

릴리즈 브랜치에서는 마지막으로 테스트를 진행하며 수정해야할 사항들을 반영합니다.

이후 반영이 다 됐고, 배포할 준비가 됐다면 `RELEASENOTE.md` 를 작성하여 변경사항에 대해서 명시하고 PR을 올립니다.

PR approve가 되면 `Finish Release`를 하여 `main` 브랜치에 merge 합니다.


