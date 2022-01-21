# RTK Query
### 소개
- 웹 애플리케이션에서 데이터를 로딩하는 흔한 케이스를 간단하게하는 진보된 데이터 패칭, 캐싱 툴
- RTK의 API들은 createSlice와 createAsyncThunk를 확장해서 만들어졌습니다.
- @reduxjs/toolkit 패키지의 추가적인 애드온으로 포함되어 있습니다.

### 핵심 기능
- 어떤 컴포넌트든 같은 쿼리를 구독하면 항상 같은 데이터를 사용할 수 있도록 보장합니다. 
- 자동으로 중복 요청을 제거하기 때문에 진행중인 요청과 성능 최적화에 대해서 걱정할 필요가 없습니다.

### 언제 사용하는가?
- 이미 Redux 어플리케이션을 가지고 있고 이미 작성된 데이터 패칭 로직을 단순화시키기 위해서
- Redux DevTools를 이용해서 상태의 히스토리 변화를 보고싶어서 (모든 액션들이 Redux DevTools에서보여짐)
- Redux 생태계에 RTK Query 기능을 통합시키고싶어서
- 애플리케이션 로직이 React밖에서 동작해야해서

### swr, react-query 과 다른 점?
- swr, react-query와 다르게 전체 API를 한 곳에서 정의함
- 한 곳에서 관리하면 캐시 무효화, 공통 앱 설정 등을 관리하기 쉬움




## 이론
다음의 API 제공
- createApi()
  - RTK Query 기능의 코어입니다. 
  - 데이터를 패치하고 변환하는 설정을 포함해서 엔드포인트들에서 어떻게 데이터를 패치하는지 정의할 수 있습니다. 
  - 대부분의 케이스에서는 Base URL당 하나의 API 슬라이스를 사용해야 합니다.
- fetchBaseQuery() 
  - 간단한 요청을 위한 fetch의 래퍼입니다. 
  - 대부분의 사용자에게 createApi의 baseQuery로 권장합니다.
  - axios와 redaxios 등으로 바꿔서 사용해도 상관은 없음
- ApiProvider 
  - Redux 스토어를 가지고 있지 않다면 Provider로 사용 가능합니다.
- setupListeners()
  - refetchOnMount와 refetchOnReconnect기능을 위해 사용되는 유틸리티입니다.

### 캐시
- 구독 시간 keepUnusedDataFor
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
### 데이터 호출 시기
도대체 데이터를 언제 가져오는가?
- use~Query hook 선언된 컴포넌트가 마운트되는 순간
- 여러 파일에서 hook 선언해도 단 1회만 데이터 fetch하여 공유

데이터를 바로 가져오기 싫은경우
- hook에 {skip : true} 를 넣어주면 된다.
```javascript
const { data, error, isLoading, isUninitialized } = useGetPokemonByNameQuery(name, { skip } );
```
매번 들고오기
- 선언된 모든 hook 마다 매번 fetech하는 것을 구현하고 싶을땐
```javascript
refetchOnMountOrArgChange=true
```
강제로 들고오기
- hook에서 가져올 수 있는 refetch 값으로 강제적으로 제어 가능
```javascript
const { refetch } = useGetPokemonByNameQuery(name);
```

특수한 조건에서 가져오기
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



---
### Hook

### 값 가져오기 (useQuery)

useQuery (자동 fetch 후 자동 캐시된 데이터 refetch)
- `useQuerySubscription` 와 `useQueryState`를 합성한 기본 후크 
- `useQueryState` 끝점에서 데이터 가져오기를 자동으로 트리거하고 구성 요소를 캐시된 데이터에 '구독'합니다.
- Redux 저장소에서 요청 상태와 캐시된 데이터를 읽습니다.

useQuerySubscription (자동 fetch 후 수동 refetch ???)
- refetch 함수를 반환하고 모든 후크 옵션을 허용합니다. 
- 끝점에서 데이터 가져오기를 자동으로 트리거하고 구성 요소를 캐시된 데이터에 '구독'합니다.

useQueryState ()
- 쿼리 상태를 반환하고 skip과 selectFromResult를 수락 합니다.
- Redux 저장소에서 요청 상태와 캐시된 데이터를 읽습니다.

useLazyQuery (수동 fetch 후 수동 캐시된 데이터 refetch)
- fetch함수, 쿼리 결과 및 마지막 약속 정보 가 포함된 튜플을 반환합니다 .
- `useQuery`와 유사하지만 데이터 가져오기가 발생하는 시기를 수동으로 제어합니다.

useLazyQuerySubscription (수동 fetch)
- fetch함수와 마지막 쿼리 결과가 있는 튜플을 반환합니다 .
- `useQuerySubscription` 와 유사하지만 데이터 가져오기가 발생하는 시기를 수동으로 제어합니다.
실제로 다음 useQuery과 같은 표준 기반 후크 useGet

### 값 변경하기 (useMutaion)
다음의 hook return 제공
- 참고로 `mutation`이란 서버에서 새 데이터를 가져와서 구 데이터를 덮어썼다는 뜻이다.
- data
  - 최신 트리거 응답에서 반환된 데이터가 있는 경우 동일한 후크 인스턴스에서 후속 트리거가 호출되면 새 데이터가 수신될 때까지 정의되지 않은 값을 반환합니다. 
  - 새 데이터로의 원활한 전환을 위해 이전 응답 데이터가 필요한 경우 구성 요소 수준 캐싱을 고려하십시오.
- error - 존재하는 경우 오류 결과.
- isUninitialized - true인 경우 mutation가 아직 발생하지 않았음을 나타냅니다.
- isLoading - true인 경우 mutation가 발생했으며 응답을 기다리고 있음을 나타냅니다.
- isSuccess - true인 경우 마지막으로 실행된 mutation에 성공적인 요청의 데이터가 있음을 나타냅니다.
- isError - true인 경우 마지막 mutation가 실행되어 오류 상태가 발생했음을 나타냅니다.
- reset - 후크를 원래 상태로 되돌리고 캐시에서 현재 결과를 제거하는 방법

