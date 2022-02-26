## 소개
- CSS in JS (JS로 CSS를 구현)
- styled-components와 거의 똑같다는 생각이 들 정도로 형태가 비슷함
- 대신에 ${props}

## 설치
```javascript
npm i @emotion/css                     // 프레임워크 무관하게 사용
npm i @emotion/styled @emotion/react   // 리액트에서 사용
```

## 사용법
### import
- css : css`스타일정의...` 이런 식으로 스타일을 만들고 재활용
- styled : styled-components와 사용법은 똑같다
```javascript
import { css } from '@emotion/react'
import styled from '@emotion/styled'
```
### style
```javascript
// styled-components 스타일
const H1 = styled.h1`
  fontSize: 20;
  ${props} => ({ color: props.color })
`
// Object 스타일
const H1 = styled.h1(
  { fontSize: 20 },
  props => ({ color: props.color })
)
```
### props 전달
```javascript
// css로 전달
const dynamicStyle = props => css` color: ${props.color}; `

// styled로 전달
const Button = styled.button`
  color: ${props => props.primary ? 'hotpink' : 'turquoise'};
<Button primary/>

const Div = styled.div(props => ({
  color: ${props => props.primary ? 'hotpink' : 'turquoise'};
}))
```

### props 검증
- shouldForwardProp
- isPropValid
```javascript
import isPropValid from '@emotion/is-prop-valid'
import styled from '@emotion/styled'

const H1 = styled('h1', { 
  shouldForwardProp: prop => isPropValid(prop) && prop !== 'color'})
  (props => ({ color: props.color}))
```

### 재사용 - 동적 스타일
```javascript
import { css } from '@emotion/react'
const dynamicStyle = props => css` color: ${props.color}; `

// 단순히 태그만 지정하는 경우
const Span = styled.span(dynamicStyle)

// 내부에서 사용
const Container = styled.div`
  ${dynamicStyle}; 
`
// 내부에서 사용하면서 스타일 추가
const Container = styled.div` 
  ${dynamicStyle} { color: green; }
`
```

### 중첩
```javascript
  & > a {  color: hotpink; } // 태그 안의 a태그에 적용
```