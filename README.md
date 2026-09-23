# 나만의 포트폴리오

동국대학교 **소프트웨어공학 6주차 과제**로 제작한 React 기반 개인 포트폴리오 웹사이트입니다. 데모 로그인 후 홈, 자기소개, 프로젝트, 연락처 화면을 탐색할 수 있습니다.

컴포넌트 분리, props 전달, `useState`를 이용한 상태 관리와 조건부 렌더링을 연습하는 프론트엔드 프로젝트입니다.

## 주요 화면

| 화면 | 구성 및 동작 |
| --- | --- |
| 로그인 | 아이디·비밀번호 입력, 데모 계정 확인, 실패 메시지 표시 |
| 홈 | 환영 문구와 소개·프로젝트·연락처 등의 요약 카드 |
| 소개 | 프로필 이미지와 자기소개, 보유 기술 목록 |
| 프로젝트 | 프로젝트 제목·설명·선택적 이미지 및 외부 링크를 카드로 표시 |
| 연락처 | 연락처 정보와 이름·이메일·메시지 입력 폼 |

헤더와 푸터는 공통으로 표시됩니다. 프로젝트 화면에는 계산기, 영상 분류 시스템, 맛집 목록에 대한 소개 데이터가 들어 있습니다. 해당 프로젝트들의 전체 구현 코드는 이 저장소에 포함되어 있지 않습니다.

## 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| UI | React 19, React DOM 19 |
| 언어 | JavaScript, JSX |
| 개발 서버·빌드 | Vite 6, `@vitejs/plugin-react` |
| 스타일 | CSS, Flexbox, CSS Grid 및 일부 인라인 스타일 |
| 정적 검사 | ESLint 9, React Hooks·React Refresh 플러그인 |

버전 범위는 [package.json](package.json), 설치 의존성은 `package-lock.json`에서 관리합니다. 별도 백엔드, 데이터베이스, API 키 또는 환경 변수 설정은 필요하지 않습니다.

## 실행 방법

Node.js와 npm, Git이 설치된 환경에서 실행합니다. 저장소에는 Node.js 버전 고정 파일이 없습니다.

```bash
git clone https://github.com/taeho01lab-alt/Software_Engineering_6week.git
cd Software_Engineering_6week
npm ci
npm run dev
```

터미널에 표시되는 `Local` 주소로 접속합니다. 포트를 직접 지정하려면 다음 명령을 사용할 수 있습니다.

```bash
npm run dev -- --port 5173
```

포트가 사용 중이면 실제 실행 주소가 달라질 수 있으므로 터미널 출력을 확인합니다.

### 데모 로그인

| 항목 | 값 |
| --- | --- |
| 아이디 | `admin` |
| 비밀번호 | `1234` |

위 값은 [src/App.jsx](src/App.jsx)에 정의된 **화면 시연용 입력값**입니다. 서버 인증이나 사용자 계정 저장은 수행하지 않습니다.

1. 데모 계정으로 로그인합니다.
2. 헤더의 **홈 / 소개 / 프로젝트 / 연락처** 버튼으로 화면을 전환합니다.
3. 프로젝트 카드에 링크가 있으면 **프로젝트 보기** 버튼으로 새 탭에서 엽니다.

로그인 여부와 현재 화면은 React 메모리 상태로만 관리되므로, 새로고침하면 로그인 화면으로 돌아갑니다. 별도 로그아웃 버튼은 없습니다.

## 개발 명령어

| 명령어 | 용도 |
| --- | --- |
| `npm run dev` | Vite 개발 서버 실행 |
| `npm run build` | 배포용 정적 파일을 `dist/`에 생성 |
| `npm run preview` | 빌드 결과를 로컬에서 확인 |
| `npm run lint` | ESLint 정적 검사 |

빌드 결과 확인은 다음 순서로 진행합니다.

```bash
npm run build
npm run preview
```

자동 테스트 스크립트와 테스트 파일은 현재 제공하지 않습니다. 이 README는 소스와 설정을 검토해 작성했으며, 이번 문서 변경 과정에서 빌드와 lint를 실행하지는 않았습니다.

## 프로젝트 구조

```text
Software_Engineering_6week/
├── index.html
├── package.json
├── package-lock.json
├── vite.config.js
├── eslint.config.js
└── src/
    ├── main.jsx                 # React 진입점, StrictMode 적용
    ├── App.jsx                  # 로그인 상태와 화면 전환 관리
    ├── App.css                  # 공통 레이아웃 및 화면 스타일
    ├── assets/                  # 프로필·프로젝트 이미지
    │   ├── calcu.png
    │   ├── dora.jpg
    │   └── jingu.png
    ├── layout/
    │   ├── Header.jsx           # 화면 전환 버튼
    │   └── Footer.jsx
    ├── pages/
    │   ├── LoginPage.jsx
    │   ├── HomePage.jsx
    │   ├── AboutPage.jsx
    │   ├── ProjectsPage.jsx
    │   └── ContactPage.jsx
    └── components/
        ├── FeatureCard.jsx
        ├── ProfileCard.jsx
        ├── SkillsList.jsx
        ├── ProjectCard.jsx
        ├── ContactInfo.jsx
        └── ContactForm.jsx
```

## 컴포넌트와 상태 흐름

```mermaid
flowchart TD
    Main[main.jsx] --> App[App.jsx]
    App --> Header[Header]
    App --> Gate{isLoggedIn}
    App --> Footer[Footer]
    Gate -->|false| Login[LoginPage]
    Gate -->|true| Pages[currentPage에 따라 화면 선택]
    Pages --> Home[HomePage / FeatureCard]
    Pages --> About[AboutPage / ProfileCard / SkillsList]
    Pages --> Projects[ProjectsPage / ProjectCard]
    Pages --> Contact[ContactPage / ContactInfo / ContactForm]
```

- `App`은 `isLoggedIn`과 `currentPage` 상태를 관리합니다.
- `LoginPage`는 입력값을 `onLogin` 콜백으로 전달하고 결과에 따라 오류 메시지를 표시합니다.
- `Header`는 전달받은 `setCurrentPage`로 선택 화면을 변경합니다.
- 각 페이지는 배열 데이터를 카드나 목록 컴포넌트의 props로 전달합니다.

React Router를 사용하지 않으므로 메뉴 선택 시 URL 경로는 바뀌지 않습니다. 화면 전환은 `currentPage`와 `switch`문을 이용한 조건부 렌더링으로 처리합니다.

## 포트폴리오 내용 수정하기

| 수정할 내용 | 파일 |
| --- | --- |
| 홈 요약 카드 | `src/pages/HomePage.jsx`의 `features` 배열 |
| 프로필 이미지·소개 | `src/components/ProfileCard.jsx` |
| 보유 기술 | `src/pages/AboutPage.jsx`의 `skills` 배열 |
| 프로젝트 제목·설명·이미지·링크 | `src/pages/ProjectsPage.jsx`의 `projects` 배열 |
| 연락처 표시 정보 | `src/components/ContactInfo.jsx` |
| 문의 입력 필드 | `src/components/ContactForm.jsx` |
| 메뉴·푸터 문구 | `src/layout/Header.jsx`, `src/layout/Footer.jsx` |
| 색상·간격·카드 배치 | `src/App.css` 및 일부 컴포넌트 인라인 스타일 |

`ProjectCard`의 `image`와 `link`는 선택 사항입니다. 값을 제공한 카드에만 이미지와 외부 링크 버튼이 표시됩니다.

## 현재 구현 범위

- 로그인은 클라이언트의 고정값 비교이며 실제 접근 제어 수단이 아닙니다. 회원가입, 세션 유지, 서버 인증 기능은 없습니다.
- 연락처 폼은 입력 UI만 구현되어 있습니다. 이메일 전송·메시지 저장·제출 처리 핸들러가 없어, 보내기 버튼을 눌러도 문의가 전달되지 않습니다. 기본 폼 제출로 화면이 다시 로드될 수 있습니다.
- 프로필, 보유 기술, 프로젝트 목록은 소스에 직접 작성된 정적 데이터입니다.
- 사진 업로드·검색·DM 기능은 제공하지 않습니다. React + Flask + SQLite로 구성된 별도 저장소 [personal-photo-gallery](https://github.com/taeho01lab-alt/personal-photo-gallery)와는 목적과 코드 구성이 다른 프로젝트입니다.
