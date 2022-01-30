# 리액트 프로젝트 생성
- npx는 신규 버전을 다운받고 설치 끝나면 지우는 방식
- 사용하지 않는 오래된 버전의 모듈을 컴퓨터에 저장하지 않게 해줌
- 프로젝트명 폴더는 사전에 만들어도되고 안만들어도 노상관
```javascript
npx create-react-app 프로젝트명
```




# View
### 스타일
- [styled-components](https://www.npmjs.com/package/styled-components) : 컴포넌트형 스타일 구현
  - ThemeProvider [blog](https://11001.tistory.com/184)
- [styled-reset](https://www.npmjs.com/package/styled-reset) : 기본 스타일 리셋

### 애니메이션
- [react-spring](https://react-spring.io/), react-use-gesture, react-use-measure : 화면 스와이프 기능 외

### 라우팅
- [react-router-dom](https://www.npmjs.com/package/react-router-dom) : 라우팅 구현
  - Link to=""
  - const navigate = useNavigate()
  - const {id} = useParams()
  - const {pathname} =useLocation()





# 로직
### 상태관리, 서버 Request
- [react-redux](https://www.npmjs.com/package/react-redux) : 상태관리
- [react-persist](https://www.npmjs.com/package/redux-persist): 상태유지 (Redux + LocalStorage, SessionStorage)
  [Wiki](https://github.com/wogns1026/Clone-Carrot/wiki/redux-persist-:-%EC%83%88%EB%A1%9C-%EA%B3%A0%EC%B9%A8-%EC%8B%9C%EC%97%90%EB%8F%84-%EC%83%81%ED%83%9C-%EC%9C%A0%EC%A7%80)
- [redux-logger](https://www.npmjs.com/package/redux-logger) : 스토어 상태변화를 로그로 출력하는 미들웨어
- [@reduxjs/toolkit](https://www.npmjs.com/package/@reduxjs/toolkit) : 상태관리 확장툴
  [공홈](https://redux-toolkit.js.org/)
  [Wiki](https://github.com/wogns1026/Clone-Carrot/wiki/RTK-Query)
- [axios](https://www.npmjs.com/package/axios) : 데이터 Request

### 타입강제
- [prop-types](https://www.npmjs.com/package/prop-types) : 변수의 타입을 명시
- [typescript](https://www.npmjs.com/package/typescript) : Javascript의 타입을 강제하는 언어

### 백앤드
- [firebase](https://www.npmjs.com/package/firebase) : 전화번호/Google 인증 구현
  [공홈](https://firebase.google.com/)





# 유틸리티
### 팝업 알림창
- [react-toastify](https://fkhadra.github.io/react-toastify/introduction/) : 팝업 알림창

### 차트
- [react-minimal-pie-chart](https://www.npmjs.com/package/react-minimal-pie-chart) : 파이차트
  [Wiki](https://github.com/snowman95/map/wiki/react-minimal-pie-chart-:-%ED%8C%8C%EC%9D%B4-%ED%8C%8C%ED%8A%B8)

### 지도
- [Naver Map API](https://www.npmjs.com/package/react-naver-maps) (유지보수 안되고 있음)
  [Wiki](https://github.com/snowman95/map/wiki/%EB%84%A4%EC%9D%B4%EB%B2%84-%EC%A7%80%EB%8F%84-API)
  - [Map](https://navermaps.github.io/maps.js.ncp/docs/naver.maps.Map.html#toc0__anchor)
  - [Marker](https://navermaps.github.io/maps.js.ncp/docs/naver.maps.Marker.html#Marker__anchor)
  - [Window](https://navermaps.github.io/maps.js.ncp/docs/naver.maps.InfoWindow.html#toc16__anchor)

### 웹 상단 타이틀
- [react-helmet](https://www.npmjs.com/package/react-helmet) : 웹사이트 상단 타이틀 수정


# 배포
- [gh-pages](https://www.npmjs.com/package/gh-pages) : 깃헙 페이지 배포
