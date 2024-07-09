## 개요
- **key-value 객체** : 'Map' 객체는 javascript 내장 객체로, key(키) - value(값) 쌍을 저장하여 관리하기 위해 사용
- **접근, 수정 가능** : 각 key(키)는 유일하며, 이를 통해 접근하거나 value(값)를 수정할 수 있음.
- **순서 반복 가능** : 삽인된 순서를 기억하므로, 순서대로 key - value 쌍을 반복(iterate)할 수 있음.

## 기본형태
```javascript
const map = new Map()  // create empthy Map
```

## 매개변수
#### 이터러블(iterable) 객체
- 이터러블 객체 받아 초기화
#### [key, value]
- 키-값 쌍의 배열을 받음

## 메서드
#### [set(key, value)](https://github.com/jamm0316/programers-codingtest/wiki/map.set())
- 키-값 쌍을 Map에 추가합니다.
#### [get(key)](https://github.com/jamm0316/programers-codingtest/wiki/Map.get())
- 주어진 키에 대응하는 값을 반환합니다.
#### [has(key)](https://github.com/jamm0316/programers-codingtest/wiki/map.has())
- 특정 키가 Map에 존재하는지 여부를 반환합니다.
#### delete(key)
- 특정 키에 해당하는 요소를 삭제합니다.
#### clear()
- 모든 요소를 삭제합니다.
#### size
- Map에 저장된 요소의 개수를 반환합니다.
#### [forEach(callback)](https://github.com/jamm0316/programers-codingtest/wiki/map.forEach)
- 각 키-값 쌍에 대해 콜백 함수를 호출합니다.

## 사용예
#### 기본적인 사용법
```javascript
const map = new Map();

// 요소 추가
map.set('key1', 'value1');
map.set('key2', 'value2');

// 요소 조회
console.log(map.get('key1')); // 'value1'

// 요소 존재 여부 확인
console.log(map.has('key2')); // true

// 요소 삭제
map.delete('key1');
console.log(map.has('key1')); // false

// 맵의 크기 확인
console.log(map.size); // 1

// 모든 요소 삭제
map.clear();
console.log(map.size); // 0
```

#### 초기화 시 이터러블 객체 사용
```javascript
const initialEntries = [['key1', 'value1'], ['key2', 'value2']];
const map = new Map(initialEntries);

console.log(map.get('key1')); // 'value1'
console.log(map.size); // 2
```

#### 반복(iteration)  
Map 객체는 삽입된 순서대로 반복할 수 있습니다. for...of 루프나 forEach 메서드를 사용할 수 있습니다.

```javascript
const map = new Map();
map.set('key1', 'value1');
map.set('key2', 'value2');

// for...of 반복문 사용
for (const [key, value] of map) {
    console.log(`${key}: ${value}`);
}
// key1: value1
// key2: value2

// forEach 메서드 사용
map.forEach((value, key) => {
    console.log(`${key}: ${value}`);
});
// key1: value1
// key2: value2
```