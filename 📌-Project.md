##  🌱 와이어 프레임
[유렉카 피그마 보러가기](https://www.figma.com/file/19K6T2yKIyFxRz4wIvrJfe/%EC%9C%A0%EB%A0%89%EC%B9%B4-fe%2Fde?node-id=2-4464&t=DCPI2oQ4ATFVlkpJ-0)
## 🪴 프로젝트 구조

```
.
├── app
│   ├── (user)
│   │   ├── find
│   │   │   └── page.tsx
│   │   ├── login
│   │   │   ├── login.module.css
│   │   │   └── page.tsx
│   │   ├── signup
│   │   │   └── page.tsx
│   │   └── userinfo
│   │       ├── page.tsx
│   │       └── userinfo.module.css
│   ├── (utm)
│   │   ├── createutm
│   │   │   ├── createutm.module.css
│   │   │   └── page.tsx
│   │   └── main
│   │       └── page.tsx
│   ├── PretendardVariable.woff2
│   ├── _app.tsx
│   ├── api
│   │   └── hello
│   │       └── route.ts
│   ├── auth
│   │   └── page.tsx
│   ├── favicon.ico
│   ├── globals.css
│   ├── layout.module.css
│   ├── layout.tsx
│   ├── loading.module.css
│   ├── loading.tsx
│   ├── page.module.css
│   ├── page.tsx
│   ├── providers.tsx
│   └── webonly
│       └── page.tsx
├── components
│   ├── CircularUnderLoad.tsx
│   ├── authes
│   │   ├── FindPW.tsx
│   │   ├── Kakao.module.css
│   │   ├── Kakao.tsx
│   │   └── findPW.module.css
│   ├── createPage
│   │   ├── CreateCategory.module.css
│   │   ├── CreateCategory.tsx
│   │   ├── CreateCopyBox.module.css
│   │   ├── CreateCopyBox.tsx
│   │   ├── CreateCopyButton.tsx
│   │   ├── CreateUTM.module.css
│   │   ├── CreateUTM.tsx
│   │   └── createCopyButton.module.css
│   ├── header
│   │   ├── BaseHeader.tsx
│   │   ├── Header.tsx
│   │   ├── RenderHeader.tsx
│   │   ├── UserModal.module.css
│   │   ├── UserModal.tsx
│   │   └── styles.module.css
│   ├── loginPage
│   │   ├── LocalLogin.module.css
│   │   ├── LocalLogin.tsx
│   │   ├── LoginBox.module.css
│   │   ├── LoginBox.tsx
│   │   ├── LoginModal.tsx
│   │   ├── UserDelModal.tsx
│   │   ├── delModal.module.css
│   │   └── loginModal.module.css
│   ├── mainPage
│   │   ├── DeleteModal.tsx
│   │   ├── MainMemoModal.tsx
│   │   ├── MainPage.tsx
│   │   ├── MainTable.tsx
│   │   ├── OutputModal.tsx
│   │   ├── ShortenModal.module.css
│   │   ├── ShortenModal.tsx
│   │   ├── TableData.ts
│   │   └── main.module.css
│   ├── renderModal
│   │   ├── RenderModal.tsx
│   │   └── renderModal.module.css
│   ├── sidebar
│   │   ├── AddUtmModal.module.css
│   │   ├── AddUtmModal.tsx
│   │   ├── ExcelAddModal.module.css
│   │   ├── ExcelAddModal.tsx
│   │   ├── PlusSideNav.tsx
│   │   ├── SideNav.tsx
│   │   ├── SlimSideNav.tsx
│   │   └── styles.module.css
│   ├── signUp
│   │   ├── SignUp.tsx
│   │   └── signup.module.css
│   └── tryUTM
│       ├── TryUTM.module.css
│       ├── TryUTM.tsx
│       └── tryUTMData.ts
├── pages
│   ├── 404.module.css
│   ├── 404.tsx
│   └── _document.tsx
├── redux
│   ├── slice
│   │   ├── addslice.ts
│   │   ├── filterSlice.ts
│   │   └── utmSlice.ts
│   └── store
│       └── store.ts
├── shared
│   ├── button
│   │   ├── Alert.tsx
│   │   ├── BlueButton.module.css
│   │   ├── BlueButton.tsx
│   │   ├── CopyButton.tsx
│   │   ├── ErrorAlert.module.css
│   │   ├── ErrorAlert.tsx
│   │   └── copy.module.css
│   └── modal
│       ├── Loading.module.css
│       ├── Loading.tsx
│       ├── Modal.tsx
│       ├── ProgressLoading.tsx
│       └── modal.module.css
└── util
    ├── async
    │   ├── Cookie.ts
    │   ├── api.ts
    │   └── axiosConfig.ts
    ├── hooks
    │   └── useAsync.ts
    ├── importTestCode.tsx
    ├── meta
    │   └── OGImage.tsx
    ├── reduxType
    │   └── type.ts
    └── type
        └── Modal.ts
```


##  🎄 프로젝트 설명

<img width="1000" alt="스크린샷 2023-04-17 오후 8 20 52" src="https://user-images.githubusercontent.com/109053875/232470474-786ae768-7740-41eb-b70c-63274fb1b203.png">

### 1. 렌더 페이지
- 기능 미리보기 뷰
- 기능 체험하기 

![제목 없는 디자인](https://user-images.githubusercontent.com/109053875/232473405-0ec4f53b-a561-4e63-b93f-678275500510.gif)1. 1. 

### 2. 로그인 && 회원가입 && 비밀번호 찾기
- 회원가입, 비밀번호 찾기 이메일 인증번호 확인
- 로그인 아이디 기억하기
- react-hook-form을 이용한 유효성 검사

<img width="1000" alt="스크린샷 2023-04-17 오후 8 20 52" src="https://user-images.githubusercontent.com/109053875/232473562-309cc445-e653-413e-934f-39dd77ffb6bc.png">

![화면_기록_2023-04-17_오후_8_48_16_AdobeExpress](https://user-images.githubusercontent.com/109053875/232475919-aa474f9c-8ffc-42d3-a56d-d8f8c9c2aa20.gif)

### 3. UTM 생성
- react-hook-form을 이용한 유효성 검사
- datalist를 이용한 input list 제공
- pending 상태를 이용한 loading 상태 구현
- 클립보드로 복사하기 기능 구현
- 반응형 CSS
- tooltip과 placeholder을 이용한 input 값 설명

![제목 없는 디자인 (2)](https://user-images.githubusercontent.com/109053875/232476994-a65d5ebc-1307-45ea-92a6-04c93ba50ef7.gif)

### 4. 기존 UTM 추가
- 기존 UTM 개별 업로드 && 엑셀을 이용한 대량 업로드 기능 구현
- form data를 이용한 파일 서버 전송

<img width="1000" alt="스크린샷 2023-04-17 오후 8 20 52" src="https://user-images.githubusercontent.com/109053875/232476146-450c7dba-ff7b-4af9-956b-d4d755a448bd.png">

### 5. 메인 페이지
- react-table을 이용한 table data 관리
- filter 기능 구현
- 메모 수정 기능 구현
- 체크박스를 이용한 UTM 삭제하기, 추출하기 기능 구현
- 클립보드로 복사하기 기능 구현


<img width="1000" alt="스크린샷 2023-04-17 오후 8 22 45" src="https://user-images.githubusercontent.com/109053875/232477246-3525eef7-1c41-445a-a94c-91a172411f3b.png">

### 6. 유저 페이지
- 유저 조회 기능 구현
- 로그아웃 기능 구현
- 회원 탈퇴 기능 구현