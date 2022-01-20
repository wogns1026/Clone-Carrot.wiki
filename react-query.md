# react-query

```javascript
  const { isLoading, error, data, isFetching } = useQuery("repoData", () =>
    fetch(
      "https://api.github.com/repos/tannerlinsley/react-query"
    ).then((res) => res.json())
  );
```

- isLoading
  - fetch를 아직 완료하지 않은 상태일 때, UI에 Loader를 랜더링
  - 캐시된 data가 없고 isFetching === true 일 때 true값이 됨
  - 의도적으로 refetch 시에도 Loader를 그려주고 싶다면 isLoading이 아닌 isFetching을 사용해야 한다.

### 데이터 호출
useQuery의 return data 값으로 서버의 응답 받을 수있다.
```javascript
 const { data } = useQuery("todos", fetchTodoList);
```

### 조작
useMutation의 return data 값으로 서버의 응답 받을 수있다.
```javascript
const postTodo = (todo) => axios.post('/api/data', { todo }) 
const { data } = useMutation(postTodo); // data = 'undefined | unknown'값이다. promise를 반환하기 때문임
const createTodo = useMutation(postTodo); // 이렇게 사용해야 한다.
createTodo.mutateAsync(todo).then((data) => console.log(data)); // 이 data값이 서버의 응답 값이다.

const { data } = useMutation(postTodo)
```

useIsMutating vs queryClient.isMutating
- queryClient.isMutating method는 현재 mutating 중 (진행 중..) 인 mutation의 수를 반환한다.
- useIsMutating 이라는 hook 역시 현재 mutating 중인 mutation의 수를 반환한다.
- 차이점
  - useIsMutating 같은 경우에는 component에서 값의 업데이트를 알 수 있다.
  - 내부적으로 MutationCache를 subscribe 하고 있기 때문에 mutating 중인 mutation 수에 변화가 있으면 component 에서 감지할 수 있는 것
  - subscribe 하던 컴포넌트가 unmount되는 순간 unsubscribe하므로 unmount되는 시점 고려해서 사용해야 한다.

```javascript
import { QueryClient } from 'react-query'
const queryClient = new QueryClient();
const isMutating = queryClient.isMutating();
```
```javascript
import { useIsFetching } from 'react-query'
 // How many queries are fetching?
 const isFetching = useIsFetching()
```