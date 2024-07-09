## 개요
- map 객체 내 특정 key 값이 존재하는지 확인
- 주어진 key가 존재하면 true, 아니면 false를 반환

## 기본형태
```javascript
map.has(key)
```

## 매개변수
#### key
- 존재 여부를 확인할 키 -> 모든 데이터 값(원시 데이터 또는 객체 데이터)일 수 있음.

## 사용예
#### 예제 1: 기본 사용법
```javascript
const map = new Map();
map.set('key1', 'value1');
map.set('key2', 'value2');

console.log(map.has('key1')); // true
console.log(map.has('key3')); // false
```

#### 예제 2: 객체를 키로 사용
```javascript
const map = new Map();
const objKey = {};
map.set(objKey, 'value');

console.log(map.has(objKey)); // true

const anotherObjKey = {};
console.log(map.has(anotherObjKey)); // false
```