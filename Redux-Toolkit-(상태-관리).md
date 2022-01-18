# Redux Toolkit
- thunk를 내장하여 다른 미들웨어 없어도 비동기 처리 가능
- useEffect 사용해도 되지만, thunk 쓰면 컴포넌트 외부에서 비동기 처리 가능
- redux-saga에서만 사용 가능했던 이미 호출한 API 요청 취소하기 사용 가능


# 구조
## 뷰와 컨트롤러를 분리
- `컨트롤러` : 모두 Custom Hook으로 제작한다.
  - 모든 데이터는 Redux에 저장되고 Redux를 거쳐서 불러온다.
- `뷰` : Hook 으로 부터 전달 받은 결과를 출력만 한다.

## 디렉토리 구조
- hooks : 공용으로 전 범위에 사용될 수 있는 기능
- Components : 공용으로 사용되는 템플릿 형태의 컴포넌트 
- redux
  - modules : 각 페이지 별 Redux slice를 이곳에 작성
    - module1.js
    - module2.js
  - configureStore.js : 리덕스 스토어 설정 파일
- Routes : 각 페이지를 이곳에 작성
  - 페이지명
    - hooks : 기능 로직을 각각의 hook으로 생성 → 이곳에서 Redux 사용
      - useHook.js
    - Comp1 : 컴포넌트 별로 분리. 본 페이지에서만 사용되어야 하며 hook에서 가져온 데이터를 단순히 화면에 출력
      - Comp1.js
    - Comp2
      - Comp2.js
    - 페이지명.js → 하위 Component를 합쳐서 최종적으로 보이는 view


# Hook (react-redux 7버전 이후로 사용가능)
`useSelector`   
- connect함수를 이용하지 않고 리덕스의 state를 조회할 수 있다.
- 리턴 값이 다를 경우 자동으로 리랜더링 처리를 한다.
- 리턴 값이 같을 경우 리랜더링 처리를 하지 않는다.
- 따라서 최대한 구체적인 값(이왕이면 원시 값)을 리턴 하도록 만드는 것이 리랜더링을 줄이는 방법이 된다.

`useDispatch`
- 생성한 action을 useDispatch를 통해 발생 시킬 수 있다
- 만들어둔 액션 생성 함수를 import한다.



# 메모이제이션
`createSelector`   
스토어를 자동으로 구독하고 있기 때문에 상태 트리가 갱신되어 컴포넌트를 다시 render 해야 되는 경우 매번 새로운 인스턴스를 생성

```javascript
import { createSelector } from '@reduxjs/toolkit'

const todosSelector = (state) => state.todos;
const undoneTodos = createSelector(
  todosSelector,  // 이 결과가 변경된 경우에만 값을 다시 구함. 그게 아니면 기존 값을 재활용
  (todos) => todos.filter((todo) => !todo.done)
);

function UndoneTasks() { 
   const tasks = useSelector(undoneTodos);
}

아래와 같이 두 값을 합성해서도 메모이제이션 가능
```javascript
const totalSelector = createSelector(
  subtotalSelector,
  taxSelector,
  (subtotal, tax) => ({ total: subtotal + tax })
)
```

---
# 비동기 처리 
`createAsyncThunk`   
createAction의 비동기 버전을 위해서 제안되었습니다. 
액션 타입 문자열과 프로미스를 반환하는 콜백 함수를 인자로 받아서 
주어진 액션 타입을 접두어로 사용하는 프로미스 생명 주기 기반의 액션 타입을 생성합니다.

### thunk 만들기
```javascript
createAsyncThunk(액션 타입 문자열, Promise반환하는 비동기 함수, 추가 옵션)
createAsyncThunk('users/fetchByIdStatus', async()=>{await ~ return}, 추가 옵션)
```
```javascript
const updateUser = createAsyncThunk(
  'users/update',
  async (userData, { rejectWithValue }) => { // thunkAPI.rejectWithValue 를 분해한 것
    const { id, ...fields } = userData;
    try {
      const response = await userAPI.updateById(id, fields);
      return response.data.user;
    } catch (err) {
      // (옵션) 오류 처리-> err.response.data가 rejected 액션에 담겨 디스패치 됨
      return rejectWithValue(err.response.data);
    }
  }
);
```
#### 추가 옵션

1. 비동기 로직 실행 전 또는 도중에 취소
```javascript
condition(arg, { getState, extra } ): boolean
```
2. true면, condition()이 false를 반환할 때 액션 자체를 디스패치하지 않도록 한다.
```javascript
dispatchConditionRejection: boolean
```
3. requestId를 만들어준다. 같은 requestId일 경우 요청하지 않는 등의 기능을 사용할 수 있게 된다.
```javascript
idGenerator(): string
```

### 반환 값
```thunk action creator```
- `pending` : 보류중/미결정
- `fulfilled` : 충족
- `rejected` : 거부됨

### 실행 과정
1. `pending` 액션을 디스패치
2. payloadCreator 콜백 호출 후 Promise 반환 대기
3. Promise 반환되면 프로미스 상태에 따라 액션 수행
- Promise가 이행된 상태 : action.payload를 `fulfilled`액션에 담아 디스패치
- Promise가 거부된 상태 : 
  - rejectedValue(value)의 반환 값을 `rejected`액션에 담아 디스패치
  - rejectedValue(value)가 없거나 반환 값이 없으면 action.error 값처럼 오류의 직렬화된 버전을 `rejected` 액션에 담아 디스패치



### thunk 사용하기
createSlice 내부 extraReducers에 작성한다.
```javascript
...
 extraReducers: (builder) => {
    builder.addCase(fetchUserById.fulfilled, (state, action) => {
      state.entities.push(action.payload);
    })
  },
```

### extraReducers
createSlice가 생성한 액션 타입 외 다른 액션 타입에 응답할 수 있도록 합니다. 
슬라이스 리듀서에 맵핑된 내부 액션 타입이 아니라, 외부의 액션을 참조하려는 의도를 가지고 있습니다.


### Builder 패턴
Builder callback의 주요 메서드
```javascript
createReducer(initialState, builderCallback)
```
```javascript
builder.addCase(actionCreator, reducer)
액션 타입과 맵핑되는 케이스 리듀서를 추가하여 액션을 처리합니다. addMatcher 또는 addDefaultCase 메서드 보다 먼저 작성되어야 합니다.
```
```javascript
builder.addMatcher(matcher, reducer)
새로 들어오는 모든 액션에 대해서 주어진 패턴과 일치하는지 확인하고 리듀서를 실행합니다.
```
```javascript
builder.addDefaultCase(reducer)
그 어떤 케이스 리듀서나 매처 리듀서도 실행되지 않았다면, 기본 케이스 리듀서가 실행됩니다.
```

### 호출
```javascript
dispatch(fetchUserById(123));
```

### thunk 결과 처리
1. redux slice 를 작성하는 곳에서 처리   
- `extraReducers`에 builder 패턴으로 작성
2. 호출 부분에서 처리
- 결과에 따라 hook을 호출해야 한다거나 하는 특수한 케이스에서 이렇게 처리해야 했음.
- `extraReducers` 여기 안에서 hook 호출이 안됨
```javascript
 dispatch(fetchUserById(userId))
    .unwrap()
    .then((originalPromiseResult) => {
      // handle result here
    })
    .catch((rejectedValueOrSerializedError) => {
      // handle error here
    })
```


### 비동기 실행 전 취소
createAsyncThunk의 세 번째 파라미터 condition 사용
```javascript
const fetchUserById = createAsyncThunk(
  'users/fetchByIdStatus',
  async (userId, thunkAPI) => {
    const response = await userAPI.fetchById(userId);
    return response.data;
  },
  {
    condition: (userId, { getState, extra }) => {
      const { users } = getState();
      const fetchStatus = users.requests[userId];
      if (fetchStatus === 'fulfilled' || fetchStatus === 'loading') {  // 취소 조건
        return false; // false 반환하면 thunk 취소됨, 그게 아니면 그대로 실행
      }
    },
    // 만약, thunk가 취소되더라도 rejected 액션이 디스패치되길 원한다면
    // 옵션의 dispatchConditionRejection 속성을 true로 설정한다. (기본값은 false)
    dispatchConditionRejection: true, 
  }
);
```

### 비동기 실행 중 취소
promise의 abort() 사용
```javascript
useEffect(() => {
    const promise = dispatch(fetchUserById(props.userId));
    return () =>  promise.abort() // 이것을 사용
  }, [props.userId]);
```

### 비동기 작업 자체를 취소
payloadCreator 내부 두번째 인자인 thunkAPI의 signal로 AbortSignal 사용

```javascript
import { createAsyncThunk } from '@reduxjs/toolkit'

const fetchUserById = createAsyncThunk(
  'users/fetchById',
  async (userId: string, {signal}) => { //thunkAPI.signal 를 사용
    const source = axios.CancelToken.source();

    //  promise.abort() 가 호출될 때 특정 함수가 실행되도록 작성 가능
    signal.addEventListener('abort', () => source.cancel());
    const response = await axios.get(`https://reqres.in/api/users/${userId}`, {
      cancelToken: source.token,
    })
    return response.data
  }
);
```


# 새로 고침 시에도 상태 유지
- 자동로그인을 원하면 localStorage를 사용 
- 브라우저를 닫으면 로그인이 풀리는 것을 원하면 sessionStorage를 사용

### 원리
1.App 이 불러와졌을 때 로컬스토리지에 있던 유저 정보 사용
2.서버에 현재 로그인 상태 재검증
3.서버가 응답한 로그인 정보로 업데이트
4.만약에 토큰이 만료되었을 시에는, 재로그인 요청

### 웹 스토리지 객체(web storage object) 개념 이해
- localStorage와 sessionStorage는 브라우저 내에 키-값 쌍을 저장
- 서버로 전송되지 않습니다. 그래서 쿠키보다 많은 데이터 저장 가능.
- 도메인·프로토콜·포트로 정의되는 오리진(origin)에 묶여있어서 프로토콜과 서브 도메인이 다르면 데이터에 접근불가

### 메서드, 프로퍼티
- 두 스토리지 객체는 동일한 메서드와 프로퍼티를 제공합니다.
- setItem(key, value) – 키-값 쌍을 보관합니다.
- getItem(key) – 키에 해당하는 값을 받아옵니다.
- removeItem(key) – 키와 해당 값을 삭제합니다.
- clear() – 모든 것을 삭제합니다.
- key(index) – 인덱스(index)에 해당하는 키를 받아옵니다.
- length – 저장된 항목의 개수를 얻습니다.

### localStorage
- 오리진(domain/port/protocol)이 같은 경우 데이터는 모든 탭과 창에서 공유됩니다.
- 오리진만 같다면 url 경로는 달라도 동일한 결과를 볼 수 있습니다.
- 브라우저나 OS가 재시작하더라도 데이터가 파기되지 않습니다.

### sessionStorage
- 현재 떠 있는 탭 내에서만 유지됩니다.
- 같은 페이지여도 탭이 다르면 다른 곳에 저장됩니다.
- 하나의 탭에 여러 iframe이 떠 있는 경우 동일 오리진에서 왔다고 취급하여 sessionStorage 공유됨
- 새로 고침할 때 sessionStorage에 저장된 데이터는 사라지지 않습니다. 하지만 탭을 닫고 새로 열 때는 사라집니다.

### redux-persist
- localStorage 또는 session에 저장하고자 하는 reducer state를 저장하여, 새로고침 하여도 저장공간에 있는 데이터를 redux에 불러오는 방식
- localStorage에 저장
```javascript
import storage from 'redux-persist/lib/storage
```
- session Storage에 저장
```javascript
import storageSession from 'redux-persist/lib/storage/session
```

### combineReducers로 리듀서 묶어주기
```javascript
import sellerInfo from "./modules/sellerInfo";
import board from "./modules/board";
import review from "./modules/review";
import article from "./modules/article";
import search from "./modules/search";
import user from "./modules/user";
import { combineReducers } from "@reduxjs/toolkit";

export const rootReducer = combineReducers({
  board,
  review,
  sellerInfo,
  article,
  search,
  user,
});
```
### persist store 정의
```javascript
import logger from "redux-logger";
import { configureStore } from "@reduxjs/toolkit";
import userReducer from "./modules/user";
import storageSession from "redux-persist/lib/storage/session";
import { persistStore, persistReducer } from "redux-persist";
import rootReducer from "./rootReducer";

const persistConfig = {
  key: "root",              // localStorage에 저장합니다.
  storage: storageSession,  // sessionStorage에 저장
  whitelist: [userReducer], // 적용 대상목록
  // blacklist: [""],       // 제외 대상목록
};

const enhancedReducer = persistReducer(persistConfig, rootReducer);

export const getStore = () => {
  const store = configureStore({
    reducer: enhancedReducer,
    middleware: (getDefaultMiddleware) => getDefaultMiddleware().concat(logger),
    devTools: process.env.NODE_ENV !== "production", //  개발자 도구 on/off
  });

  const persistor = persistStore(store);
  return { store, persitor };
}
// store는 Provider에 전달하여 리덕스 스토어를 사용하기 위함이고
// persistor는 PersistGate에 전달하여 로컬/세션 스토리지를 사용하기 위함
```

`주의` 아래와 같이 사용하면 저장되지 않은 변수를 export 한 것이라서 Error 발생

// did not work
```javascript
export default () => {
const store = createStore(pReducer, middleware);
const persistor = persistStore(store);
return { store, persistor };
};
```
// did not work
```javascript
export const store = createStore(pReducer, middleware);
export const persistor = persistStore(store);

// did work
export default function configureStore() {
  const store = createStore(enhancedReducer);
  const persistor = persistStore(store);
  return { store, persistor };
};

```


### persist store 사용
```javascript
// src/index.js
import React from "react";
import ReactDOM from "react-dom";
import App from "./Components/App";
import { ThemeProvider } from "styled-components";
import { Provider } from "react-redux";
import { configureStore } from "redux/configureStore";
import { PersistGate } from "redux-persist/integration/react";
import { ToastContainer } from "react-toastify";
import "react-toastify/dist/ReactToastify.css";
import theme from "styles/theme";

// 아래처럼 함수 실행 결과를 받아서 사용해야 함. store, persistor 를 다이렉트로 못 가져옴
const { store, persistor } = configureStore()

ReactDOM.render(
  <Provider store={store}>
    <PersistGate loading={null} persistor={persistor}> // 이것을 추가한다.
      <React.StrictMode>
        <ThemeProvider theme={theme}>
          <App />
          <ToastContainer />
        </ThemeProvider>
      </React.StrictMode>
    </PersistGate>
  </Provider>,
  document.getElementById("root")
);

```