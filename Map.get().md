## 개요
- map 객체에서 key에 해당하는 value를 반환
- key가 없다면 'undefinded' 반환

## 기본형태
```javascript
map.get(key)
``

## 매개변수
#### key
- 값을 가져올 키 -> 키는 모든 데이터 타입(원시 데이터 또는 객체 데이터)일 수 있음.

## 사용예
#### 예제 1: 기본 사용법
```javascript
const map = new Map();
map.set('key1', 'value1');
map.set('key2', 'value2');

console.log(map.get('key1')); // 'value1'
console.log(map.get('key3')); // undefined
```

#### 예제 2: 객체를 키로 사용
```javascript
const map = new Map();
const objKey = {};
map.set(objKey, 'value');

console.log(map.get(objKey)); // 'value'

const anotherObjKey = {};
console.log(map.get(anotherObjKey)); // undefined
```