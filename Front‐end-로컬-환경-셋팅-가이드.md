# 개요
프론트엔드 프로젝트 로컬환경 구성 가이드입니다.

# 개발환경 셋팅
## 사용 tool 및 언어
- tool : `IntelliJ IDE`
- language : `Javascript` (`TypeScript` 적용)
  - `node 20.14.15`
- framework : `React 18.3.1`

## node 설치
```bash
brew install nvm # nvm(node version manager) 설치
nvm install 20   # node js 20 설치
nvm use 20.10.0  # 프로젝트에서 20을 사용
```

## 프로젝트 셋팅
```bash
npm install
```

## 프로젝트 실행
```bash
npm start
```

이후 `localhost:3000`으로 접근이 정상적으로 되는지 확인.

## IntelliJ Run configuration setting
`Run Configuration` 에 진입.

![image](https://github.com/user-attachments/assets/2f7ec72e-6301-4c1c-8937-6a63d130a3bb)


npm 관련 설정 추가.

![image](https://github.com/user-attachments/assets/c91d3f07-a811-4bd9-b8b5-bdf1ff076527)


아래 사진과 같이 셋팅 (node interpreter를 node js 20버전으로 셋팅)

![image](https://github.com/user-attachments/assets/baa6d64f-144c-4d7e-a1ba-9f7fed672696)


## IntelliJ Code style configuration
JS, TS, HTML에 대해서 아래 사진과 동일하게 셋팅.

![image](https://github.com/user-attachments/assets/f41a4981-3461-467a-b0f2-86bbff2ad597)

![image](https://github.com/user-attachments/assets/ec2c990a-7672-45cf-9de2-f7d08f4bd922)

![image](https://github.com/user-attachments/assets/4cc08617-d406-409b-a528-a8328084d3cb)

![image](https://github.com/user-attachments/assets/06be48f8-8d47-4740-8039-8bf99a63b7a9)


