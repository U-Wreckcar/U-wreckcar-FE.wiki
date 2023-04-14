# 🌱 프로젝트 구조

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