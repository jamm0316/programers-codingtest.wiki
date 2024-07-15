## 개요
- 배열의 모든 요소를 고정된 값으로 채우는 메서드
- 배열의 시작 인덱스부터 끝 인덱스전까지 지정한 값으로 채움

## 기본형태
```javascript
array.fill(value[, start[, end]])
```

## 매개변수
#### value
- 배열을 채울 값.
#### start(optional)
- 시작 인덱스. 기본값은 0.
#### end(optional)
- 끝 인덱스. 기본값은 배열의 길이. 끝 인덱스는 포함되지 않음.

## 사용예
#### 기본사용법
- 배열의 모든 요소를 특정값으로 채움
```javascript
let array = [1, 2, 3, 4, 5];
array.fill(0);
console.log(array); // [0, 0, 0, 0, 0]
```
#### 시작인덱스 지정
```javascript
let array = [1, 2, 3, 4, 5];
array.fill(0, 2);
console.log(array); // [1, 2, 0, 0, 0]
```
#### 시작과 끝 인덱스 지정
```javascript
let array = [1, 2, 3, 4, 5];
array.fill(0, 1, 3);
console.log(array); // [1, 0, 0, 4, 5]
```
### 유사배열 객체의 경우 length가 다를 수 있음
```javascript
let arrayLike = {0: 1, 1: 2, 2: 3, length: 5};
let array = Array.from(arrayLike);

// 배열의 길이는 5이지만 요소는 3개만 존재합니다.
console.log(array); // [1, 2, 3, undefined, undefined]

// fill 메서드를 사용하여 배열의 일부를 채웁니다.
array.fill(0, 3);
console.log(array); // [1, 2, 3, 0, 0]
```