## 개요
- map 객체에 키-값을 추가하거나 업데이트 할 때 사용
- map 객체에 주어진 키를 설정하고 이에 대응하는 값을 지정

## 기본형태
```javascript
map.set(key, value)
```

## 매개변수
#### key
- 키로 사용할 값 -> 모든 데이터 타입(원시 데이터, 객체 데이터)일 수 있음.
#### value
- 키에 대응하는 값 -> 모든 데이터 타입일 수 있음.

## 사용예
#### 예제 1: 기본 사용법
```javascript
const map = new Map();
map.set('key1', 'value1');
map.set('key2', 'value2');
console.log(map.get('key1')); // 'value1'
console.log(map.get('key2')); // 'value2'
```

#### 예제 2: 키 업데이트
```javascript
const map = new Map();
map.set('key1', 'value1');
map.set('key1', 'newValue');
console.log(map.get('key1')); // 'newValue'
```

#### 예제 3: 객체를 키로 사용
```javascript
const map = new Map();
const objKey = {};
map.set(objKey, 'value');
console.log(map.get(objKey)); // 'value'
```