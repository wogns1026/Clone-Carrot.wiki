# RTK Query

### 언제 사용하는가?
- Redux를 사용하는 환경 에서 데이터 fetching 로직 단순화, View와 로직 분리
- Redux DevTools를 이용해서 상태의 히스토리 변화를 보고싶을때 (모든 액션들이 Redux DevTools에서보여짐)

### 기능
- `구독(공유)` : 동일 쿼리 구독하면 동일 데이터 보장
- `자동 Refetch` : 데이터 변경 시 자동으로 최신 데이터를 받아옴
- `캐싱(중복 요청 제거 / 성능최적화)` : 한 번만 서버에 요청하고 캐시 데이터를 반환
- `테그시스템` : 같은 쿼리여도 테그가 다르면 각각 다른 결과가 독립적으로 저장됨
- `자동 Hook 생성` : 쿼리 상태(결과 값, 에러 값)와 요청 상태(쿼리전, 로딩중, 패치중, 성공, 에러)를 반환하는 Hook 생성
  - 데이터 fetch 시 매번 loading state를 따로 작성하지 않아도 됨

### 비교
`fetch 라이브러리 사용한 방법`
```javascript
const { data } = axios 등을 통해 비동기 fetch

const [loading, setLoading] = useState(true);
useEffect(()=>if(data) setLoading(false),[]);
```

`Redux + fetch 라이브러리 사용한 방법`
```javascript
createAsyncThunk 를 통해 비동기 fetch
createSlice 내부에서 Thunk 결과 상태(pending, fulfilled, rejected)에 따라 State 업데이트 구문 작성

const [loading, setLoading] = useState(true);
useEffect(()=>if(data) setLoading(false),[]);
```

`RTK Query 사용한 방법`
```javascript
const { data, isLoading } = useSomeQuery();
```



### 규칙
1. 동일 서버에서 요청되는 Base URL이 같은 모든 앤드포인트들은 하나의 createApi에 작성   
※ 여러 서버인 경우 각 서버에 대해 별도의 API 조각을 만들 수 있음


### API
`createApi()`
- fetch, mutation 방법 정의 
- 동일 Base URL에 하나의 API 슬라이스 사용

`fetchBaseQuery()` 
- 간단한 요청을 위한 fetch의 래퍼이자 권장 값
- axios와 redaxios 등으로 바꿔서 사용해도 상관은 없음

`ApiProvider`
- Redux 스토어를 가지고 있지 않다면 Provider로 사용 가능합니다.

`setupListeners()`
- refetchOnMount와 refetchOnReconnect기능을 위해 사용되는 유틸리티입니다.


### 캐시
`구독 시간 keepUnusedDataFor`
- 기본적으로 구독자 참조 수가 0에 도달한 후 60초(1분)간 캐시 유지
- 전체 endpoints에 글로벌하게 설정해줄 수도 있고, 각 endpoints별로도 설정 가능
```javascript
export const api = createApi({
  baseQuery: fetchBaseQuery({ baseUrl: '/' }),
  // global configuration for the api
  keepUnusedDataFor: 30,
  endpoints: (builder) => ({
    getPosts: builder.query({
      query: () => `posts`,
      // configuration for an individual endpoint, overriding the api setting
      keepUnusedDataFor: 5,
    }),
  }),
})
```

### 정리
`데이터 호출 시점`
- use~Query hook 선언된 컴포넌트가 마운트되는 순간
- 여러 파일에서 hook 선언해도 단 1회만 데이터 fetch하여 공유

`데이터를 바로 가져오기 싫은경우`
- hook에 {skip : true} 를 넣어주면 된다.
```javascript
const { data, error, isLoading, isUninitialized } = useGetPokemonByNameQuery(name, { skip } );
```

`매번 fetch`
- 선언된 모든 hook 마다 매번 fetech하는 것을 구현하고 싶을땐
```javascript
refetchOnMountOrArgChange=true
```

`강제 fetch`
- hook에서 가져올 수 있는 refetch 값으로 강제적으로 제어 가능
```javascript
const { refetch } = useGetPokemonByNameQuery(name);
```

`특수한 조건에서 가져오기`
- 윈도우 창 포커스 시 refetch
```javascript
refetchOnFocus: true,
```

- 네트워크 재연결 시 refetch
```javascript
refetchOnReconnect: true,
```





---
## 실무 

### API 서비스 만들기
```javascript
// src/services/pokemon.js
// createApi를 import하기위해 React 엔트리 포인트 사용 (맨끝에 query 까지만 쓰면 자동으로 훅 안만들어줌)
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query/react'

// base URL과 엔드포인트들로 서비스 정의
export const pokemonApi = createApi({
  reducerPath: 'pokemonApi',
  baseQuery: fetchBaseQuery({ baseUrl: 'https://pokeapi.co/api/v2/' }),
  endpoints: (builder) => ({
    getPokemonByName: builder.query({
      query: (name) => `pokemon/${name}`,
    }),
  }),
})

// 정의된 엔드포인트에서 자동으로 생성된 훅을 함수형 컴포넌트에서 사용하기 위해 export
// 이름은 반드시 use카멜케이스엔드포인트명Query 로 지어야 함
export const { useGetPokemonByNameQuery } = pokemonApi
```


### 스토어에 서비스 추가

```javascript
// src/store.js
import { configureStore } from '@reduxjs/toolkit' // Or from '@reduxjs/toolkit/query/react'
import { setupListeners } from '@reduxjs/toolkit/query'
import { pokemonApi } from './services/pokemon'

export const store = configureStore({
  reducer: {
    // 특정 top-level slice에서 생성된 리듀서를 추가
    [pokemonApi.reducerPath]: pokemonApi.reducer,
  },
  // 캐싱, 요청 취소, 폴링 등등 유용한 rtk-query의 기능들을 위한 api 미들웨어 추가
  middleware: (getDefaultMiddleware) =>
    getDefaultMiddleware().concat(pokemonApi.middleware),
})

// 옵셔널, refetchOnFocus/refetchOnReconnect 기능을 위해 필요함
// setupListeners 문서를 참고 - 커스텀을 위한 옵셔널 콜백을 2번째 인자로 받음
setupListeners(store.dispatch)
```

### 애플리케이션을 Provider로 감싸기
```javascript
import { Provider } from 'react-redux'
import App from './App'
import store from './app/store'

const rootElement = document.getElementById('root')
render(
  <Provider store={store}>
    <App />
  </Provider>,
  rootElement
)
```

### 사용하기
```javascript
// 사용할 컴포넌트
import { useGetPokemonByNameQuery } from './services/pokemon'

export default function App() {
  // 자동으로 데이터를 패치하고 쿼리 값을 가져오는 쿼리 hook을 사용
  const { data, error, isLoading } = useGetPokemonByNameQuery('bulbasaur')
  // 각각의 hooks은 생성된 엔드포인트에서도 접근 가능함
  // const { data, error, isLoading } = pokemonApi.endpoints.getPokemonByName.useQuery('bulbasaur')
  // 혹은 useQuery 사용 : 유틸리티 불리언 값인 isLoading, isFetching, isSuccess, isError 로 가장 최근의 요청에 대한 값을 제공
```

### 요청 과정 예시
- 순서대로 data, error, isLoading, isFetching의 결과
- 최초 fetch하면 isLoading, isFetching 모두 true → false
- 동일 데이터 fetch하면 그대로
- 다른 데이터 fetch하면 isLoading은 그대로 isFetching 이 false → true → false

![image](https://user-images.githubusercontent.com/89284542/150451051-1b5c8736-990f-439c-b9c0-d34b0ce3edfe.png)