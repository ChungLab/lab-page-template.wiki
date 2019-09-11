# 폰트 바꾸는 법

## 전체 본문의 폰트 바꾸는 법

1. https://fonts.google.com/ 에서 원하는 폰트를 찾아 우측의 + 아이콘을 클릭하여 선택한다.

1. 화면 하단의 Family Selected 를 클릭하면 아래와 같은 문구가 보인다.
   * `<link href="https://fonts.googleapis.com/css?family=Nanum+Myeongjo&display=swap" rel="stylesheet">`
   * `font-family: 'Nanum Myeongjo', serif;`

1. Repository의 파일 리스트에서 css 폴더 안의 gcTheme4.scss 파일을 연다.
   1. 위에서 찾은 폰트의 웹주소를 파일에 추가한다. 통상 파일 초반에 추가한다.

      `@import url(https://fonts.googleapis.com/css?family=Nanum+Myeongjo);`

   1. 몇 줄 아래에 보면 $base-font-family: 라며 폰트 리스트가 있다. 위에서 찾은 font-family 이름을 적어놓는다.

      `$base-font-family: 'Nanum Myeongjo', serif, 'Noto Sans KR'`
   1. 여러 개의 이름을 comma 로 구분하여 나열할 수 있고, 순서대로 쓰인다. (첫번째 폰트가 not available 하면 두번째 폰트..)

## 특정 부분의 폰트 바꾸는 법

### 메뉴 바의 메인 로고 폰트
위의 내용을 그대로 하되, 마지막 `$base-font-family` 대신 `.navbar-brand` 영역의 `font-family:` 를 바꾸는 것이 포인트이다.

1. Repository 파일 리스트에서 _sass 폴더 안의 _header.scss 파일을 연다

1. .navbar-brand {  } 섹션 안에 font-family: 항목을 적절히 바꾼다. 

      `font-family: 'Rock Salt', sans-serif, 'Noto Sans KR'`

1. gcTheme4.scss 에서 명시한 font-family 의 웹주소가 선언이 되어 있는지 꼭 확인한다. (위 내용 참고)

      `@import url(https://fonts.googleapis.com/css?family=Rock+Salt);`
