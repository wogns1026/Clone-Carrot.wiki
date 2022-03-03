## emotion 소개
- CSS in JS (JS로 CSS를 구현)
- 문서 : https://emotion.sh/docs/introduction
- React 전용 버전과 프레임워크 무관하게 사용하는 버전 존재
  - npm i @emotion/css                     // 프레임워크 무관하게 사용
  - npm i @emotion/styled @emotion/react   // 리액트에서 사용


### 사용 방법
1.인라인 : jsx를 임포트하고 tag안의 css에 바로 작성
2.css : 스타일을 템플릿 리터럴 or 객체 or 객체 배열로 받고 클래스 이름을 반환
3.styled : CSS 컴포넌트 생성 (styled-components와 사용법 동일)

### pragma