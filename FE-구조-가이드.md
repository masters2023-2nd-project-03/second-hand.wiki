# 폴더 구조 설계 (수정해야함)

```jsx
my-app/
├── public/
│   ├── index.html
│   └── favicon.ico
├── src/
│   ├── components/
│   │   ├── Button/
│   │   │   ├── Button.jsx
│   │   │   └── Button.module.css
│   │   └── ...
│   ├── containers/
│   │   ├── MainPage/
│   │   │   ├── MainPage.js
│   │   │   └── MainPage.css
│   │   └── ...
│   ├── services/
│   │   ├── api.js
│   │   └── ...
│   ├── utils/
│   │   ├── helpers.js
│   │   └── ...
│   ├── assets/
│   │   ├── images/
│   │   └── icons/
│   ├── redux/
│   │   ├── actions/
│   │   ├── reducers/
│   │   └── store.js
│   ├── App.js
│   ├── App.css
│   ├── index.js
│   └── index.css
├── .gitignore
├── package.json
└── README.md
```

1. **components**: 이 폴더에는 재사용 가능한 프레젠테이션 컴포넌트를 저장합니다. 각 컴포넌트는 자체 폴더를 가지며 관련 JavaScript와 CSS 파일이 함께 저장되어 있습니다.
2. **containers**: 이 폴더에는 각 페이지 또는 뷰에 해당하는 컨테이너 컴포넌트를 저장합니다. 컨테이너 컴포넌트는 상태 관리, 데이터 가져오기 등의 로직을 처리하고 하위 프레젠테이션 컴포넌트에 전달합니다.
3. **services**: 이 폴더에는 API 호출, 인증, 데이터 처리 등의 서비스 로직을 포함하는 파일을 저장합니다.
4. **utils**: 이 폴더에는 프로젝트 전반에 걸쳐 사용되는 유틸리티 함수와 도구를 저장합니다.
5. **assets**: 이 폴더에는 이미지, 아이콘, 폰트 등의 정적 리소스를 저장합니다.
6. **redux**: 이 폴더에는 Redux 관련 코드를 저장합니다. 이 폴더는 Redux를 사용하는 경우에만 필요하며, 필요에 따라 다른 상태 관리 라이브러리의 코드를 여기에 저장할 수도 있습니다.