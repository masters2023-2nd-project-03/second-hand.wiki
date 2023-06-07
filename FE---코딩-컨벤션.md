# 코드 컨벤션

### 1. `표현식 함수` 및 `람다 표기법`을 사용합니다. 그리고 props는 `구조 분해할당`을 사용합니다.
```jsx
const Button = ({name, _onClick}) => {
...
}
```
### 2. ES module에서 export는 `export default`를 사용합니다.
```jsx
import React from 'react';

const MyComponent = () => {
  return (
    <div>
      <h1>Hello, John!</h1>
    </div>
  );
};

export default MyComponent;
```

### 3. 스타일 제어는 `Styled-component` 라이브러리를 활용합니다. 
```jsx
import styled from 'styled-components';

// 스타일드 컴포넌트로 만들 컴포넌트
const StyledButton = styled.button`
  background-color: ${(props) => props.theme.primaryColor};
  color: ${(props) => props.theme.textColor};
  font-size: 16px;
  padding: 10px 20px;
  border: none;
  border-radius: 4px;
  cursor: pointer;
`;

// 테마 인터페이스
interface Theme {
  primaryColor: string;
  textColor: string;
}

// 테마 객체
const theme: Theme = {
  primaryColor: 'blue',
  textColor: 'white',
};

// 컴포넌트 사용 예제
const App: React.FC = () => {
  return (
    <ThemeProvider theme={theme}>
      <div>
        <StyledButton>Click me</StyledButton>
      </div>
    </ThemeProvider>
  );
};

export default App;

```