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
실제로 다음 useQuery과 같은 표준 기반 후크 useGetQuery