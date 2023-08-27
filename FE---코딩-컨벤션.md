# 코드 컨벤션

### 1. 항상 arrow function을 사용합니다.(function 키워드 ❌) 그리고 props는 구조 분해할당을 사용합니다.
```jsx
const Button = ({name, onClick}) => {
...
}
```

### 2. `import React from ‘react’`를 쓰지 않습니다. 그리고 `export`가 아닌 `export default`를 사용합니다.
```jsx
const MyComponent = () => {
  return (
    <div>
      <h1>Hello, John!</h1>
    </div>
  );
};

export default MyComponent;
```
### 3. ('react' 같이) 내장 -> API 요청 관련 파일 -> 내부 순으로 import 문의 순서를 유지합니다. 각 항목별로 줄바꿈을 통해 구분합니다.
```
import React, { useState, useEffect, useCallback } from "react";
import { useSelector, useDispatch } from "react-redux";

import { ACCESS_TOKEN } from '../../constants/login';
import useAsync from '../../hooks/useAsync';
import { getCategory } from '../../api/category';

import * as S from './styles';
import { Category, Item } from '../../constants/types';
import { getWatchProducts } from '../../api/product';
import { ITEM_DETAIL } from '../../constants/routeUrl';
import NavBarTitle from '../../components/NavBarTitle';
import SecondHandItem from '../../components/SecondHandItem';
```


## 4. Styled Component는 S-dot 네이밍 컨벤션을 따릅니다.
```jsx
// MainPage/index.jsx
import * as S from ./styles.js;

const MainPage = () => {
	return (
    	<S.MainPageLayout>
      		<S.Header>
      			<S.HeaderTitle>메인 페이지</HeaderTitle>
      			<S.HeaderNav>
      				<S.HeaderNavList>
      					// active속성을 props로 전달해서 css를 설정
      					<S.HeaderNavItem active>홈</S.HeaderNavItem>
      					<S.HeaderNavItem>메뉴1</S.HeaderNavItem>
      					<S.HeaderNavItem>메뉴2</S.HeaderNavItem>
      				</S.HeaderNavList>
      			</S.HeaderNav>
      		</S.Header>
      		<S.Content>
      			<SlideContent>
      				<ContentItem>1</S.ContentItem>
      				<ContentItem>2</S.ContentItem>
      				<ContentItem>3</S.ContentItem>
      			</SlideContent>
      		</S.Content>
      		<S.Footer>
      			하단 내용
      		</S.Footer>
      	</S.MainPageLayout>
    )
}
  
// MainPage/styles.js

export const MainPageLayout = styled.div``;
export const Header = styled.header``;
export const HeaderTitle = styled.h1``;
export const HeaderNav = styled.nav``;
export const HeaderNavList = styled.ul``;
export const HeaderNavItem = styled.li`
	color: ${({active}) => active ? 'blue' : '#fff'}
`;
export const Content = styled.nav``;
export const Footer = styled.footer``;

// components/SlideContent/index.jsx
export const ContentItem = ({children}) => {
	return (
    	<ContentItemLayout>
     		{children}
      	</ContentItemLayout>
    )
}

const SlideContent = (props) => {
  	const { children } = props;
  
	return (
    	<SlideContentLayout>
      		{children}
      	</SlideContentLayout>
    )
}
```