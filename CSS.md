### 개행 기준 설정

- 영문, 중문, 국문 모두 고려해서 가장 자연스러운 형태 

```css
body {
    word-break: keep-all;
    word-wrap: break-word;
}
```

### Q)IE10+에서 @keyframes가 실행되지 않을 때

@media query 내에서 @keyframes이 선언되었는지 확인한다.  
@media query 내에서 @keyframes이 선언되면 작동하지 않음.  
@media query 내에서는 호출만 가능

### image transform 뭉개짐처리(해결방안이 아님, 테스트 참고)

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