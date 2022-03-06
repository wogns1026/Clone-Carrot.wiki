# Error 모음

## Render 하는 컴포넌트 내부에 useNavigate를 사용하는 경우
code
```javascript
render(
  <SideBarLandingPage />
)
```
error
```
useNavigate() may be used only in the context of a <Router> component.
TypeError: Cannot read properties of undefined (reading 'pathname')
```
해결 방안
- Router를 MemoryRouter로 변경
  - MemoryRouter는 브라우저의 주소와 무관하다.(일체 건들이지 않음)
  - 브라우저가 아닌 환경에서 쓰기 좋다.
  - 테스트 환경, 임베디드 웹앱, 리액트 네이티브 등에서 사용한다.

```diff
render(
+ <MemoryRouter initialEntries={[{ pathname: '/' }]}>
    <SideBarLandingPage />
+ </MemoryRouter>
)
```

## Render 하는 컴포넌트 내부에 redux를 사용하는 경우
- 참고 : https://redux.js.org/usage/writing-tests#connected-components
error
```
could not find react-redux context value; please ensure the component is wrapped in a <Provider>
```
해결 방안
- custom render 함수를 생성
```
// reduxRender.js
import React from 'react'
import { render as rtlRender } from '@testing-library/react'
import { Provider } from 'react-redux'
import { createStore } from 'redux'
// Import your own reducer
import rootReducer from '../modules'

const userReducer = createStore(rootReducer)

function render(
    ui,
    { preloadedState, store = userReducer, ...renderOptions } = {}
) {
    function Wrapper({ children }) {
        return <Provider store={store}>{children}</Provider>
    }
    return rtlRender(ui, { wrapper: Wrapper, ...renderOptions })
}

// re-export everything
export * from '@testing-library/react'
// override render method
export { render }
```

```diff
- import { render } from '@testing-library/react'
+ import { render } from '../reduxRender'
```
