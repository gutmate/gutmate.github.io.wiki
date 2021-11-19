### mobile Safari input name 혹은 placeholder 값에 따른 키보드 자동완성 제안 종류

```html
<input type="text" name="">
<input type="text" name="lname">
<input type="text" name="fname">
<input type="text" name="username">
```

```html
<input type="text" placeholder="주소">
<input type="text" placeholder="전화번호">
```

2개 모두 적용되었을 경우 name 값이 우선순위가 있는 것으로 보임

```html
<input type="text" name="lname" placeholder="주소">
<input type="text" name="lname" placeholder="해주세요"> <!-- 초성 ㅈㅅ이 들어가서 주소와 동일한 기능을 하는 것으로 보임 -->
```

#### 자동완성을 원하지 않을 때 방법

문자 사이에 공백으로 인식되지만 넓이가 0인 `&#xFEFF;` 넣어서 처리  
사용자가 볼 때는 "주소" 로 보이지만 브라우저가 해석할 때는 "주 소" 로 해석되어서 자동완성 제안이 뜨지 않음

```html
<input type="text" name="lname" placeholder="주&#xFEFF;소">
```

