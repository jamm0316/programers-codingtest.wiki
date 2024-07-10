## 개요
- 배열 메서드 중 하나
- 배열의 각 요소를 순환하며 콜백함수를 호출
- 그 결과를 모아 새로운 배열을 만들며, 기존 배열은 유지한다.

## 반환값
- callbackFunction에서 정의한 함수의 return값을 요소를 순환하며 실행하고, 이들을 배열의 형태로 반환
- [array.forEach](https://github.com/jamm0316/programers-codingtest/wiki/Array.forEach()) 메서드와 다른 점은 배열을 반환한다는 점이며, forEach()메서드는 값을 반환한다.

## 기본형태
```javascript
arr.map(callback(element, index, array), thisArg));
```
### 매개변수
#### callback(element, index, array)
- element : 처리할 현재 요소
- index(선택사항) : 처리할 현재 요소의 인덱스
- array(선택사항) : 'map'을 호출할 배열
#### thisArg(선택사항)
- 'callback'함수에서 this로 사용할 값

## 사용예

### 기본 사용법: 배열의 각 요소를 두 배로 만드는 예제입니다.
```javascript
const numbers = [1, 2, 3, 4];
const doubled = numbers.map(number => number * 2);
console.log(doubled); // [2, 4, 6, 8]
```
### 객체 배열에서 특정 속성 값 추출:
```javascript
const users = [
    { name: 'Alice', age: 25 },
    { name: 'Bob', age: 30 },
    { name: 'Charlie', age: 35 }
];
const names = users.map(user => user.name);
console.log(names); // ['Alice', 'Bob', 'Charlie']
```
### 인덱스와 함께 사용:
```javascript
const numbers = [1, 2, 3, 4];
const indexedNumbers = numbers.map((number, index) => `${index}: ${number}`);
console.log(indexedNumbers); // ['0: 1', '1: 2', '2: 3', '3: 4']
```
### thisArg 사용:
```javascript
const multiplier = {
    factor: 2
};

function multiply(element) {
    return element * this.factor;
}

const numbers = [1, 2, 3, 4];
const doubled = numbers.map(multiply, multiplier);
console.log(doubled); // [2, 4, 6, 8]
```