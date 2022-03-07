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
  - https://reactrouter.com/docs/en/v6/api#memoryrouter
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
- custom render 파일을 별도로 작성
```
// customRender.js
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

## Helmet
error
```
The above error occurred in the <HelmetDispatcher> component:
```

해결 방안
```diff
// customRender.js
import { HelmetProvider } from 'react-helmet-async'

function render(
    ui,
    { preloadedState, store = userReducer, ...renderOptions } = {}
) {
    function Wrapper({ children }) {
        return (
            <Provider store={store}>
+             <HelmetProvider>{children}</HelmetProvider>
            </Provider>
        )
    }
    return rtlRender(ui, { wrapper: Wrapper, ...renderOptions })
}
```



## 아래는 아직 확인해보지는 못한 내용


### 문제
react-redux를 사용하는 중에 useSelector를 호출하는 영역에서 아래와 같은 에러가 발생했다.
문제 해결을 위해서 찾아보니 useSelector의 mock이 필요. 그리고 그 mock에는 store도 mock으로 연결
```
could not find react-redux context value; please ensure the component is wrapped in a <Provider>
```

### 준비

Step 1: import react-redux in your test file:
```javascript
import * as reactRedux from 'react-redux'
```

Step 2: spy on useSelector and useDispatch :
```javascript
describe('test suite', () => {
  const useSelectorMock = jest.spyOn(reactRedux, 'useSelector')
  const useDispatchMock = jest.spyOn(reactRedux, 'useDispatch')
  ...
})
```

Step 3: make sure the mocks are cleared before each test case:
```javascript
beforeEach(() => {
  useSelectorMock.mockClear()
  useDispatchMock.mockClear()
})
```

### 사용
Mocking out state

```javascript
it('does something', () => {
  // ARRANGE
  useSelectorMock.mockReturnValue({/* State goes here */})
  
   ...
   /* RENDER COMPONENT AND ASSERT HERE */
})
```

Testing whether or not useDispatch has been called
```javascript
it('does something', () => {
  // ARRANGE
  const dummyDispatch = jest.fn()
  useDispatchMock.mockReturnValue(dummyDispatch)
  /* SANITY CHECK */
  expect(dummyDispatch).not.toHaveBeenCalled()
  ...
  /* RENDER COMPONENT AND ASSERT HERE */
})
```
혹은 아래와 같이 store를 연결
```javascript
useSelectorMock.mockReturnValue({ // myStore })
useDispatchMock.mockReturnValue(jest.fn())
```


전체 모습
```javascript
import * as redux from "react-redux";
describe('dispatch mock', function(){    
    it('should mock dispatch', function(){
        //arrange
        const useDispatchSpy = jest.spyOn(redux, 'useDispatch'); 
        const mockDispatchFn = jest.fn()
        useDispatchSpy.mockReturnValue(mockDispatchFn);

        //action
        triggerYourFlow();

        //assert
        expect(mockDispatchFn).toHaveBeenCalledWith(expectedAction);

        //teardown
        useDispatchSpy.mockClear();
    })
}});
```