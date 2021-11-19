### mobile Safari input name 혹은 placeholder 값에 따른 키보드 자동완성 종류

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
```
