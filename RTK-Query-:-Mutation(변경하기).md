## 값 변경하기 (useMutaion)

### Hook
```javascript
const UseMutationTrigger, UseMutationResult | SelectedUseMutationResult = api.endpoints.updatePost.useMutation(options)
const UseMutationTrigger, UseMutationResult | SelectedUseMutationResult = api.useUpdatePostMutation(options)

// Trigger를 실행하면 Mutation Request 됨 (Post, Put, Delete 등)
type UseMutationTrigger<T> = (arg: any) => Promise<{ data: T } | { error: BaseQueryError | SerializedError }>
type UseMutationResult<T> = {
  1.Base query state
  2.Derived request status booleans
  3.A method to manually unsubscribe from the mutation call and reset the result to the uninitialized state
}



### 옵션
```javascript
type UseQueryOptions = {
  pollingInterval?: number
  refetchOnReconnect?: boolean
  refetchOnFocus?: boolean
  skip?: boolean
  refetchOnMountOrArgChange?: boolean | number
  selectFromResult?: (result: UseQueryStateDefaultResult) => any
}
```


### 반환 값
```javascript
type UseMutationTrigger<T> = (arg: any) => Promise<{ data: T } | { error: BaseQueryError | SerializedError }>
type UseMutationResult<T> = {
  1.Base query state
    originalArgs?: unknown // Arguments passed to the latest mutation call. Not available if using the `fixedCacheKey` option
    data?: T // Returned result if present
    error?: unknown // Error result if present
    endpointName?: string // The name of the given endpoint for the mutation
    fulfilledTimestamp?: number // Timestamp for when the mutation was completed

  2.Derived request status booleans
    error - 존재하는 경우 오류 결과.
    isUninitialized - true인 경우 mutation가 아직 발생하지 않았음을 나타냅니다.
    isLoading - true인 경우 mutation가 발생했으며 응답을 기다리고 있음을 나타냅니다.
    isSuccess - true인 경우 마지막으로 실행된 mutation에 성공적인 요청의 데이터가 있음을 나타냅니다.
    isError - true인 경우 마지막 mutation가 실행되어 오류 상태가 발생했음을 나타냅니다.

  3.A method to manually unsubscribe from the mutation call and reset the result to the uninitialized state
    reset - 후크를 원래 상태로 되돌리고 캐시에서 현재 결과를 제거
}
```



### 작성방법
데이터 Request
```javascript
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query'

const api = createApi({
  baseQuery: fetchBaseQuery({
    baseUrl: '/',
  }),
  tagTypes: ['Post'],          // 사용할 테그명을 나열
  endpoints: (build) => ({
     addPost: build.mutation({ // query가 아닌 mutation으로 작성
      query: (body) => ({
        url: `posts`,
        method: 'POST',
        body,
      }),
      invalidatesTags: [{ type: 'Post', id: 'LIST' }], // Mutation을 적용 시킬 대상 Tag
    }),
    updatePost: build.mutation({
      query: ({ id, ...patch }) => ({
        url: `post/${id}`,
        method: 'PATCH',
        body: patch,
      }),
      // Pick out data and prevent nested properties in a hook or selector
      transformResponse: (response, meta, arg) => response.data, // 필요한 응답 데이터만 반환
      invalidatesTags: ['Post'], // {type:'Post'}와 동일한 구문
```


호출
```javascript
const [addPost, { isLoading }] = useAddPostMutation()
```
- trigger 함수를 직접 사용하지 않고 아래와 같이 handle 함수를 만들어 사용
```javascript
const handleAddPost = async () => {
  try {
    await addPost(post).unwrap()
    setPost(initialValue)
  } catch {
    toast({
      title: 'An error occurred',
      description: "We couldn't save your post, try again!",
      status: 'error',
      duration: 2000,
      isClosable: true,
    })
  }
}
```

### 활용
`다른 컴포넌트 간 Mutation Hook 결과 공유하기` (좀더 확인이 필요한 부분임!!!)
- 같은 fixedCacheKey를 사용하면 됨
```javascript
  const [updatePost, result] = useUpdatePostMutation({
    fixedCacheKey: 'shared-update-post',
  })
```
