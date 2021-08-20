### `Object`

```javascript
const data = {
    "key1": "value1",
    "key2": "value2",
    "key3": "value3",
    "key4": "value4"
}

Object.keys(data); // ["key1", "key2", "key3", "key4"] :: IE 10+
Object.values(data); // ["value1", "value2", "value3", "value4"] :: not workinkg IE
```

#### Object.values와 동일한 기능 IE에서 구현

```javascript
const valuesData = Object.keys(data).map(function(key){
    return data[key];
}); // ["value1", "value2", "value3", "value4"]
```
---