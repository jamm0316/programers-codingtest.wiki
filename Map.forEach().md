## 개요
- map.prototype.forEach 메서드는 Map 객체의 각 요소에 대해 제공된 콜백함수를 한번 씩 실행.
- 삽입된 순서대로 각 키-값 쌍에 대해 콜백 함수 호출

## 기본형태
```javascript
map.forEach(callbackFunction[, thisArg])
```

## 매개변수
#### callbackFunction
- 각 요소에 대해 실행할 수 있는 함수 (세 가지 인수를 받음 : value, key, map)
    - value : 현재 처리 중인 요소의 값
    - key : 현재 처리 중인 요소의 키
    - map : 현재 반복 중인 맵 객체
- callbackFunction의 형태
```javascript
function callbackFunction(value, key, map) {
    // 요소에 대한 작업
}
```

#### thisArg(선택사항)
- callbackFunction을 사용할 때 this로 사용할 값.
- 비워두면 undefined 사용

## 사용예
#### 예제 1: 기본 사용법
```javascript
const map = new Map();
map.set('key1', 'value1');
map.set('key2', 'value2');

map.forEach((value, key) => {
    console.log(`${key}: ${value}`);
});
// 출력:
// key1: value1
// key2: value2
```

예제 2: thisArg 사용
```javascript
const map = new Map();
map.set('key1', 'value1');
map.set('key2', 'value2');

const obj = {
    prefix: 'Key is',
};

map.forEach(function(value, key) {
    console.log(`${this.prefix} ${key}, Value is ${value}`);
}, obj);
// 출력:
// Key is key1, Value is value1
// Key is key2, Value is value2
```