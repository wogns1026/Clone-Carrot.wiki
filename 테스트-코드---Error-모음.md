# Error 모음

## Render 하는 컴포넌트 내부에 useNavigate를 사용하는 경우
code
```javascript
render( <SideBarLandingPage /> )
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



## 컴포넌트 내부에 특정 요소를 IntersectionObserver 로 감시하여 교차 되었을때 트리거가 되는 형태의 케이스
error
```
Error: Uncaught [ReferenceError: IntersectionObserver is not defined]
```

기존 code
```
import { InViewHookResponse, IntersectionOptions } from './index';
export declare function useInView({ threshold, delay, trackVisibility, rootMargin, root, triggerOnce, skip, initialInView, }
?: IntersectionOptions)
: InViewHookResponse;

const { ref: intersectionRef, inView } = useInView({initialInView: false})

<div ref={intersectionRef}>
교체 된 경우에만 특정 요소 나타남... -> 이 요소를 검증하려고 하는 것임
```

해결 방안
- 교체된 것으로 인식하도록 만들어주기
- 참고 자료 : https://morioh.com/p/0450b0ecb36b
```javascript
import { mockAllIsIntersecting } from 'react-intersection-observer/test-utils'

mockAllIsIntersecting(true)
```

```javascript
mockAllIsIntersecting(isIntersecting:boolean)
isIntersecting모든 현재 IntersectionObserver 인스턴스에서 설정합니다

mockIsIntersecting(element:Element, isIntersecting:boolean)
isIntersecting특정 요소의 IntersectionObserver에 대해 설정합니다

intersectionMockInstance(element:Element): IntersectionObserver
(모의) 인스턴스 intersectionMockInstance를 얻으려면 요소와 함께 메소드를 호출하십시오
이를 사용하여 observeunobserve 및 IntersectionObserver를 감시할 수 있습니다 .
```






## 이벤트로 인해 dom에 조작을 가하는 경우

잘못 된 코드
```javascript
fireEvent.change("",...)
검증 시 변경사항 감지 불가
```

```javascript
await waitFor(()=> {
   fireEvent.change("",...)
   fireEvent.change("",...)
   }
)

검증 시 변경사항 감지 가능
```

## 컴포넌트 내부에서 axios를 사용하여 data fetch를 하는 경우
error
```
Node.js v17.6.0
/Users/mac-rent/Documents/GitHub/vos-proto/node_modules/axios/lib/core/createError.js:16
  var error = new Error(message);
              ^
Error: Network Error

● Test suite failed to run
  Jest worker encountered 4 child process exceptions, exceeding retry limit
  at ChildProcessWorker.initialize (node_modules/jest-worker/build/workers/ChildProcessWorker.js:185:21)
```
해결 방안
- axios-mock-adapter 패키지 사용
- https://github.com/ctimmerm/axios-mock-adapter
```javascript
import MockAdapter from 'axios-mock-adapter'
import axios from 'axios'
const mockAxios = new MockAdapter(axios, { delayResponse: 200 })

이렇게 선언만 해줘도 network error가 해결 될 수도 있음
아래와 같이 특정 url에 대한 응답 값을 작성해줄 수도 있음

const mock = jest.fn()
const data = {응답 값}
mock.onGet('https://api.themoviedb.org/3/movie/now_playing').reply(200, {
    data
  });

```


## 컴포넌트 내부에서 localStorage를 사용하는 경우
아래와 같이 코드를 추가
```
const localStorageMock = (function () {
        let store = { 
          스토어 키 : 값,
          searchHistory: '집' 
        }
        return {
            getItem(key) {
                return store[key] || null
            },
            setItem(key, value) {
                store[key] = value.toString()
            },
            removeItem(key) {
                delete store[key]
            },
            clear() {
                store = {}
            }
        }
    })()
    Object.defineProperty(window, 'localStorage', {
        value: localStorageMock
    })

```

혹은 패키지를 설치하여 더 간단하게 작성도 가능
- https://github.com/skidding/react-mock
```javascript
import { LocalStorageMock } from '@react-mock/localstorage'

<LocalStorageMock items={{ searchHistory: '집' }}>
  <컴포넌트/>
</LocalStorageMock>              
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