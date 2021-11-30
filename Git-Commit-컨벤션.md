## 커밋 메시지 구조
```
<header>      (*필수)
<BLANK LINE>
<body>        (*필수)
<BLANK LINE>
<footer>      (선택)
```

## 커밋 메시지 형식
### header (제목)
- 50자로 제한 / 마침표 제외 / 현재 시제로 작성 / 명령이나 설명하듯 작성
- type(scope): short summary 형태로 작성
```
type (*필수): 커밋 유형
scope (선택): 변경 대상 (함수, 클래스, 파일명 등)
short summary (*필수): 변경 내용 한줄요약
```
```
type 으로 올 수 있는 목록
  feat: 새로운 기능의 추가
  fix: 버그 수정
  docs: 문서 수정
  style: 스타일 관련 기능 (코드 포맷팅, 세미콜론 누락, 코드 자체의 변경이 없는 경우)
  refactor: 코드 리펙토링
  test: 테스트 관련 코드
  build : 빌드 관련 파일 수정 (예: gulp, broccoli, npm)
  ci : CI 설정 파일 수정
  perf : 성능 개선
  chore : 그 외 자잘한 수정
```
### body (본문)
- 현재 시제로 작성 / 명령이나 설명하듯 작성
- 무엇을 왜 변경하였는지 내용과 이유 설명, 설명을 위해 Before/After 포함할 수 있음.
### footer (바닥글)
- 주요 변경 사항 및 사용 중단에 대한 정보
- issue나 pr이 에 대한 정보 포함될 수 있음
```
  Fixes #<issue number>
  Closes #<issue number>
  Closes #123, #456, #789
  Closes #<pr number>
```
## 부록
### 깃 메시지 작성법
1. Git GUI 프로그램 사용하는 경우   
제목 / 본문 따로 작성   
2. 터미널에서 작성하는 경우
에디터 설정
```
$ git config --global core.editor vim
```
템플릿 파일 생성
```
$ git config --global commit.template ./template.txt

type(scope): short summary
<BLANK LINE>
<body>
<BLANK LINE>
<footer>
```
커밋 작성
```
$ git commit
템플릿 나타남
수정완료
```


## 참고문서
https://gist.github.com/stephenparish/9941e89d80e2bc58a153
