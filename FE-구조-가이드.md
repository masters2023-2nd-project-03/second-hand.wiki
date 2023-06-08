# 폴더 구조 

### **모든 폴더명과 파일명은 kebab-case로 작성합니다.**

```jsx
- src/
--- components/
----- app/
------- index.ts
------- component.tsx
------- style.ts
----- list/
------- index.ts
------- component.tsx
------- style.ts
----- list-item/
------- index.ts
------- component.tsx
------- style.ts
--- hooks/
----- use-click-outside.ts
----- use-scroll-detect.ts
--- context/
----- session.ts
```

1. **components**: 이 폴더에는 컴포넌트를 저장합니다.
2. **hooks**: 이 폴더에는 재사용이 가능한 custom hook을 저장합니다. 
3. **context**: 이 폴더에는 Context API와 관련된 파일들을 저장합니다.