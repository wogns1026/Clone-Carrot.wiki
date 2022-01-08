## Get 요청
useAxios Hook을 만들어서 사용
```javascript

// Hook의 일부내용
useAxios = (opts, axiosInstance = defaultAxios) => {
  ...
  axiosInstance(opts)
  .then((data) => { setState({ ...state, loading: false, data: data.data });})
  .catch((error) => setState({ ...state, loading: false, error }));
  ...
}
// 호출
const {loading, data, error } = useAxios({url: `/board`});
```
```java
@GetMapping
    public ResponseEntity<Page<Board>> getBoard(Pageable pageable){
    ...
    }
@GetMapping(value = "/dtl/{boardId}")
    public ResponseEntity<Map<String, Object>> getBoardDtl(@PathVariable Long boardId){
    ...
    }
```

## 쿼리 요청 방법

#### params 전달
params에 값을 넣어주면 ?size=10&page=1 이런 쿼리스트링으로 전달이 됨
```
const {loading, data, error } = useAxios({
  url: `/hot-articles`, 
  params: {
    size:10,
    page:1,
  }
}),
```

#### 0번 페이지 부터 20개(default=20) 조회
```
http://localhost:8080/hot-articles?page=0
```

#### 0번 페이지 부터 20개(default=5) 조회
```
http://localhost:8080/hot-articles?page=0&size=5
```

#### id의 역순으로 0번 페이지부터 5개 조회
```
http://localhost:8080/hot-articles?page=0&size=5&sort=id.desc
```



## Post 요청
왜 인지는 모르겠는데 useAxios Hook으로 안보내진다...
```javascript
import axios from "axios";
board = {
  userId: 1,
  content: "내용",
  image: "Image",
  regTime: new Date(),
}
axios.create({ baseURL: "http://localhost:8080/api/v1" }).post("/board", board),
```
서버
```java
@PostMapping
    public ResponseEntity<Map<String, Object>> saveBoard(@RequestBody Board board){
    ...
    }
```
---
## @RequestParam
- 1개의 HTTP 요청 파라미터를 받기 위해서 사용
- 필수 값 (default임) : required=true (못받으면 400 error발생)
- 선택 값 : required=false
- 기본 값 설정 : defaultValue 옵션 설정   

## @RequestBody
- 클라이언트가 전송하는 Json(application/json) 형태의 HTTP Body 내용을 Java Object로 변환
- Json이나 XML과 같은 형태의 데이터를 MessageConverter를 통해 Java 객체로 "변환"한다. 그래서 생성자나 Setter함수가 없어도 값이 매핑됨
- Post method에 사용된다. Get method는 Body가 없으므로 error 발생

## @ModelAttribute
- 클라이언트가 전송하는 multipart/form-data 형태의 HTTP Body 내용과 HTTP 파라미터의 값들을 생성자나 Setter를 통해 주입하기 위해 사용
- 매핑시키는 파라미터의 타입이 객체의 타입과 일치하는지를 포함한 다양한 검증(Validiation) 작업이 추가적으로 진행

## Response의 pageable 객체
- 현재 페이지 번호 : {pageNumber}번
- 전체 페이지 수 : {totalPages}번
- 한 페이지 당 요소 : pageSize 개
- 모든 페이지 모든 요소 :  totalElements = (pageSize * totalPages)

```javascript
"content":[
{
    "content": [
        {"id": 1, "username": "User 0", "address": "Korea", "age": 0},
        {"id": 5, "username": "User 4", "address": "Korea", "age": 4}
    ],
    "pageable": {
        "sort": {
            "sorted": false, // 정렬 상태
            "unsorted": true,
            "empty": true
        },
        "pageSize": 5, // 한 페이지에서 나타내는 원소의 수 (게시글 수)
        "pageNumber": 0, // 페이지 번호 (0번 부터 시작)
        "offset": 0, // 해당 페이지에 첫 번째 원소의 수
        "paged": true,
        "unpaged": false
    },
    "totalPages": 20, // 페이지로 제공되는 총 페이지 수
    "totalElements": 100, // 모든 페이지에 존재하는 총 원소 수
    "last": false,
    "number": 0,
    "sort": {
        "sorted": false,
        "unsorted": true,
        "empty": true
    },
    "size": 5,
    "numberOfElements": 5,
    "first": true,
    "empty": false
}
```