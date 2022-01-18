# Redux Toolkit
### 요약
- 리덕스를 더 편하게 사용하기 위한 패키지
- thunk를 내장하여 다른 미들웨어 없어도 비동기 처리 가능
- useEffect 사용해도 되지만, thunk 쓰면 컴포넌트 외부에서 비동기 처리 가능
- redux-saga에서만 사용 가능했던 이미 호출한 API 요청 취소하기 사용 가능

### 구현 방식
- 뷰와 컨트롤러를 분리
- `컨트롤러` : 모두 Custom Hook으로 제작한다.
  - 모든 데이터는 Redux에 저장되고 Redux를 거쳐서 불러온다.
- `뷰` : Hook 으로 부터 전달 받은 결과를 출력만 한다.

### 디렉토리 구조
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


### Install
```javascript
npm i react-redux @reduxjs/toolkit
```

### 사용법
- createSlice로 name, state, action을 정의한다.

```javascript
// redux/modules/sellerInfo.js
const sellerInfo = createSlice({
  name: "sellerInfoReducer",
  initialState: {
    currentRequestId: "",
    loading: "idle",
    error: null,
    sellers: [],
    buyReviewsWithSellerInfo: [],
  },
  reducers: {
     액션명: (state, action) => {
         state.sellers 와 같이 state.변수명으로 접근 가능하다. state.slice명.state 가 아님!!
         action.payload 는 전달 받은 데이터 값이다. (관행적으로 이렇게 사용)
         state.sellers = action.payload; 와 같이 사용할 수 있다. -> 내부적으로 immer 를 사용하기 때문에 mutaion 하게 작성해도 되는 것!
     }
  },
}
export const {action1, action2} = state.actions; // reducers 안에 작성한 액션을 반환해준다.
export const sellersSelector = (state) => state.sellerInfo.sellers; // 작성한 slice 안의 특정 값을 가져온다. 주의할 점은 slice명.state값 이렇게 접근

export default sellerInfo.reducer; // 이것을 외부에서 받아서 사용하게된다.
```


## Hook
- (react-redux 7버전 이후로 사용가능)
### useSelector
- connect함수를 이용하지 않고 리덕스의 state를 조회할 수 있다.
- 리턴 값이 다를 경우 자동으로 리랜더링 처리를 한다.
- 리턴 값이 같을 경우 리랜더링 처리를 하지 않는다.
- 따라서 최대한 구체적인 값(이왕이면 원시 값)을 리턴 하도록 만드는 것이 리랜더링을 줄이는 방법이 된다.

### useDispatch
- 생성한 action을 useDispatch를 통해 발생 시킬 수 있다
- 만들어둔 액션 생성 함수를 import한다.



## 메모이제이션
### createSelector  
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


## 비동기 처리 
### createAsyncThunk
- createAction의 비동기 버전을 위해서 제안되었습니다. 
- 액션 타입 문자열과 프로미스를 반환하는 콜백 함수를 인자로 받습니다.
- 주어진 액션 타입을 접두어로 사용하는 프로미스 생명 주기 기반의 액션 타입을 생성합니다.

### thunk 만들기
```javascript
createAsyncThunk(액션 타입 문자열, Promise반환하는 비동기 함수, 추가 옵션)
createAsyncThunk('users/fetchByIdStatus', async()=>{await ~ return}, 추가 옵션)
```
```javascript
export const fetchArticleById = createAsyncThunk(
  "article/fetchArticleById",
  async (articleId, { rejectWithValue }) => { // thunkAPI.rejectWithValue 를 분해한 것이다.
    return axios
      .create({ baseURL })
      .get(`/articles/${articleId}`)
      .then((res) => {
        if (!res.data.data) { // 서버에서 정상 응답(200)을 줬어도 데이터가 문제가 있을 수 있으므로 제어해준다.
          return rejectWithValue("No Article Data");
        }
        // 이곳에서 필요한 로직을 작성해줄 수 있다.
        return res.data.data; // 이 반환 값을 호출부에서 바로 가져올 수도 있고, 스토어에 저장해줄 수도 있다.
      })
      .catch((error) => rejectWithValue(error.res.data));
  }
);
```
### 추가 옵션

- 비동기 로직 실행 전 또는 도중에 취소
```javascript
condition(arg, { getState, extra } ): boolean
```
- true면, condition()이 false를 반환할 때 액션 자체를 디스패치하지 않도록 한다.
```javascript
dispatchConditionRejection: boolean
```
- requestId를 만들어준다. 같은 requestId일 경우 요청하지 않는 등의 기능을 사용할 수 있게 된다.
```javascript
idGenerator(): string
```

### 반환 값 : thunk action creator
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
- createSlice 내부 extraReducers에 작성한다.
- extraReducers
  - createSlice가 생성한 액션 타입 외 다른 액션 타입에 응답할 수 있도록 합니다. 
  - 슬라이스 리듀서에 맵핑된 내부 액션 타입이 아니라, 외부의 액션을 참조하려는 의도를 가지고 있습니다.

```javascript
const article = createSlice({
...
 extraReducers: (builder) => {
    builder.addCase(fetchUserById.fulfilled, (state, action) => {
      state.entities.push(action.payload);
    })
  },
}
```



### Builder 패턴
Builder callback의 주요 메서드
```javascript
createReducer(initialState, builderCallback)
```
액션 타입과 맵핑되는 케이스 리듀서를 추가하여 액션을 처리합니다. addMatcher 또는 addDefaultCase 메서드 보다 먼저 작성되어야 합니다.
```javascript
builder.addCase(actionCreator, reducer)
```
새로 들어오는 모든 액션에 대해서 주어진 패턴과 일치하는지 확인하고 리듀서를 실행합니다.
```javascript
builder.addMatcher(matcher, reducer)
```
그 어떤 케이스 리듀서나 매처 리듀서도 실행되지 않았다면, 기본 케이스 리듀서가 실행됩니다.
```javascript
builder.addDefaultCase(reducer)
```

### 호출
```javascript
import { useDispatch } from "react-redux";

const dispatch = useDispatch();
dispatch(fetchUserById(123)); // useDispatch를 직접적으로 사용하면 안된다.
```

### thunk 결과 처리
1. redux slice 를 작성하는 곳에서 처리   
- `extraReducers`에 builder 패턴으로 작성

2. 호출 부분에서 처리
- 결과에 따라 hook을 호출해야 한다거나 하는 특수한 케이스에서 사용 가능
- `extraReducers` 여기 안에서 hook 호출이 안됨
```javascript
 dispatch(fetchUserById(userId))
    .unwrap()
    .then(res) => { // 이 res가 바로 createAsyncThunk함수에서 then 부분의 return 값
      // handle result here
    })
    .catch(err) => {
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