### 개행 기준 설정

영문, 중문, 국문 모두 고려해서 가장 자연스러운 형태
- 해당 요소에 넓이 값(`width:${number}px`)이 있어야 적용
- `min-width:0` 하면 적용이 가능하나 부작용 있을 수 있으니 테스트 필요

```css
body {
    word-break: keep-all;
    word-wrap: break-word;
}
```
> https://codepen.io/witblog/full/yXOxmB/

---
### Q)IE10+에서 @keyframes가 실행되지 않을 때

@media query 내에서 @keyframes이 선언되었는지 확인한다.  
@media query 내에서 @keyframes이 선언되면 작동하지 않음.  
@media query 내에서는 호출만 가능

---
### image transform 뭉개짐처리(해결방안이 아님, 작업할 때 해당 방법 참고)

```css
img {
    image-rendering: crisp-edges;
    image-rendering: pixelated;
}
```

```css
img {
    -webkit-perspective: 1;
}
```

target-densitydpi 설정
```html
<meta name="viewport" content="target-densitydpi=device-dpi, user-scalable=0, initial-scale=1.0, minimum-scale=1.0, maximum-scale=1.0, width=device-width" />
```

---
### display: flex

#### `align-items: stretch` IE에서 적용되지 않을 때

`align-items: stretch`는 부모의 height영역 만큼 늘어나게 해주는데 `height`의 지정없이 `min-height` 속성으로만 높이가 잡혀있는 경우에는 IE에서 적용이 되지 않는다.

편법으로 아래와 같이 height를 지정해두면 적용이 가능하다.
```css
.flex-container {
    min-height: 100%;
    height: 0;
}
```

---
### input checkbox readonly 처리
input뒤에 label 위치할 때
```html
<input type="checkbox" id="checkbox" readonly>
<label for="checkbox">체크박스</label>
```
```css
input[type="checkbox"][readonly]+label {
    pointer-events: none;
}
```

---
### 확장자명을 유지하면서 파일명만 말줄임 표시(Flexbox)
```html
<div class="filename">
    <span class="filename__base">this-file-has-a-really-really-really-long-filename.</span>
    <span class="filename__extension">pdf</span>
</div>
```
```css
.filename {
    display: flex;
    min-width: 0;
}
.filename__base {
    text-overflow: ellipsis;
    white-space: nowrap;
    overflow: hidden;
}
.filename__extension {
    flex-shrink: 0;
}
```

---
### Flexbox 에서 특수문자 개행되지 않을 때

`flex-basis: 0`, `min-width: 0` 필요

```html
<div class="flex-container">
    <div class="flex-item"></div>
    <div class="flex-item">$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$$</div>
</div>
```
```css
.flex-container {
    display: flex;
}
.flex-item:nth-child(1) {
    flex-shrink: 0;
    width: 100px;
}
.flex-item:nth-child(1) {
    flex: 1 1 0px; /* IE11, Chrome 공통으로 적용, IE11는 0px이라고 단위까지 적어야 적용 가능(영역을 잡아주는 기능) */
    /* flex-basis: 0; */ /* IE11 */
    min-width: 0; /* Chrome */
}
```

