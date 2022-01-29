## 값 변경하기 (useMutaion)
- useMutation은 자동으로 실행되지 않는다. 
- trigger 함수를 호출하면 결과를 반환되는 방식이다.

```javascript
import { createApi, fetchBaseQuery } from '@reduxjs/toolkit/query'

const api = createApi({
  baseQuery: fetchBaseQuery({
    baseUrl: '/',
  }),
  tagTypes: ['Post'], 
  endpoints: (build) => ({
    updatePost: build.mutation({
      query: ({ id, ...patch }) => ({
        url: `post/${id}`,
        method: 'PATCH',
        body: patch,
      }),
      // Pick out data and prevent nested properties in a hook or selector
      transformResponse: (response, meta, arg) => response.data,
      invalidatesTags: ['Post'],
```

작성
```javascript
  addPost: build.mutation<Post, Partial<Post>>({
      query: (body) => ({
        url: `posts`,
        method: 'POST',
        body,
      }),
      invalidatesTags: [{ type: 'Post', id: 'LIST' }],
    }),
```
호출
- endpoint 이름이 trigger 함수명
- trigger 함수를 실행해야 mutation이 동작함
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


### 반환 값
- data
  - 최신 트리거 응답에서 반환된 데이터가 있는 경우 동일한 후크 인스턴스에서 후속 트리거가 호출되면 새 데이터가 수신될 때까지 정의되지 않은 값을 반환합니다. 
  - 새 데이터로의 원활한 전환을 위해 이전 응답 데이터가 필요한 경우 구성 요소 수준 캐싱을 고려하십시오.
- error - 존재하는 경우 오류 결과.
- isUninitialized - true인 경우 mutation가 아직 발생하지 않았음을 나타냅니다.
- isLoading - true인 경우 mutation가 발생했으며 응답을 기다리고 있음을 나타냅니다.
- isSuccess - true인 경우 마지막으로 실행된 mutation에 성공적인 요청의 데이터가 있음을 나타냅니다.
- isError - true인 경우 마지막 mutation가 실행되어 오류 상태가 발생했음을 나타냅니다.
- reset - 후크를 원래 상태로 되돌리고 캐시에서 현재 결과를 제거하는 방법


다른 컴포넌트 간 Mutation Hook 결과 공유하기
- 같은 fixedCacheKey를 사용하면 됨
```javascript
  const [updatePost, result] = useUpdatePostMutation({
    fixedCacheKey: 'shared-update-post',
  })
```
