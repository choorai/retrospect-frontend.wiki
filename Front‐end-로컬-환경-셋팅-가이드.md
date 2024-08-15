# 개요
프론트엔드 프로젝트 로컬환경 구성 가이드입니다.

# 개발환경 셋팅
## 사용 tool 및 언어
- tool : `IntelliJ IDE`
- language : `Javascript` (`TypeScript` 적용)
  - `node 16.18.104`
- framework : `React 18.3.1`

## node 설치
```bash
brew install nvm # nvm(node version manager) 설치
nvm install 16   # node js 16 설치
nvm use 16.20.2  # 프로젝트에서 16을 사용하기에, nvm에서 현재 프로젝트는 16버전을 사용할 것이라 명시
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

