### mobile Safari input name 혹은 placeholder 값에 따른 키보드 자동완성 제안 종류

```html
<input type="text" name=""> <!-- 표기되지 않음 -->
<input type="text" name="lname"> <!-- last name 제안 표기 -->
<input type="text" name="fname"> <!-- first name 제안 표기 -->
<input type="text" name="username"> <!-- name 제안 표기 -->
```

```html
<input type="text" placeholder="주소"> <!-- 주소 제안 표기 -->
<input type="text" placeholder="전화번호"> <!-- 전화번호 제안 표기 -->
<input type="text" placeholder="이름을 입력해주세요"> <!-- 주소 제안 표기 --><!-- 초성 ㅈㅅ이 들어가서 주소와 동일한 기능을 하는 것으로 보임 -->
<input type="text" placeholder="이름을 입력해주세요"> <!-- 초성 ㅈㅅ이 들어가서 주소와 동일한 기능을 하는 것으로 보임 -->
```

특수한 경우

```html
<input type="text" placeholder="이름을 입력해주세요"> <!-- 주소 제안 표기 // 초성 ㅈㅅ이 들어가서 주소와 동일한 기능을 하는 것으로 보임 -->
<input type="text" placeholder="입력해주세요(이름)"> <!-- 이름 제안 표기 // 중복으로 제안 문자가 들어갈 경우 나중에 쓰인 문자에 대한 것으로 제안 -->
```

`name`, `placeholder` 모두 적용되었을 경우 name 값이 우선순위가 있는 것으로 보임

```html
<input type="text" name="lname" placeholder="주소"> <!-- Last name 제안 표기 -->
```

#### 자동완성을 원하지 않을 때 방법

문자 사이에 공백으로 인식되지만 넓이가 0인 `&#xFEFF;` 넣어서 처리  
사용자가 볼 때는 "주소" 로 보이지만 브라우저가 해석할 때는 "주 소" 로 해석되어서 자동완성 제안이 뜨지 않음

```html
<input type="text" name="lname" placeholder="주&#xFEFF;소">
```

