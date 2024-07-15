## 배열 (Array)의 속성과 메서드

### length
- 배열의 요소 개수를 나타내는 속성.
```javascript
const list = [1, 2, 3];
console.log(list.length); // 3
```
### push()
- 배열의 끝에 하나 이상의 요소를 추가합니다.
```javascript
list.push(4);
console.log(list); // [1, 2, 3, 4]
```
### pop()
- 배열의 마지막 요소를 제거하고 그 요소를 반환합니다.
```javascript
const lastElement = list.pop();
console.log(lastElement); // 4
console.log(list); // [1, 2, 3]
```
### shift()
- 배열의 첫 번째 요소를 제거하고 그 요소를 반환합니다.
```javascript
const firstElement = list.shift();
console.log(firstElement); // 1
console.log(list); // [2, 3]
```
### unshift()
- 배열의 시작 부분에 하나 이상의 요소를 추가하고 새로운 길이를 반환합니다.
```javascript
list.unshift(0);
console.log(list); // [0, 2, 3]
```
### indexOf()
- 배열에서 특정 요소를 찾고, 해당 요소의 첫 번째 인덱스를 반환합니다. 요소가 없으면 -1을 반환합니다.
```javascript
const index = list.indexOf(2);
console.log(index); // 1
```
### [includes()](https://github.com/jamm0316/programers-codingtest/wiki/arr.includes())
- 배열에 특정 요소가 포함되어 있는지 확인합니다.
```javascript
const hasTwo = list.includes(2);
console.log(hasTwo); // true
```
### [splice()](https://github.com/jamm0316/programers-codingtest/wiki/arr.splice())
- 배열의 기존 요소를 삭제 또는 교체하거나 새 요소를 추가하여 배열의 내용을 변경합니다.
```javascript
list.splice(1, 1, 10); // 인덱스 1에서 1개의 요소를 제거하고 10을 추가
console.log(list); // [0, 10, 3]
```
### slice()
- 배열의 일부를 선택하여 새로운 배열로 반환합니다.
```javascript
const newList = list.slice(1, 3);
console.log(newList); // [10, 3]
```
### [map()](https://github.com/jamm0316/programers-codingtest/wiki/Array.map())
- 배열 내의 모든 요소에 대해 제공된 함수를 호출한 결과를 모아 새로운 배열을 생성합니다.
```javascript
const squaredList = list.map(x => x * 2);
console.log(squaredList); // [0, 20, 6]
```
### filter()
- 배열 내의 모든 요소에 대해 제공된 함수를 호출한 결과가 true인 요소를 모아 새로운 배열을 생성합니다.
```javascript
const filteredList = list.filter(x => x > 5);
console.log(filteredList); // [10]
```
### reduce()
- 배열을 하나의 값으로 줄입니다.
```javascript
const sum = list.reduce((accumulator, currentValue) => accumulator + currentValue, 0);
console.log(sum); // 13
```

### [forEach()](https://github.com/jamm0316/programers-codingtest/wiki/Array.forEach())
-  배열을 순회하며 callbackFunction을 호출합니다.
```javascript
array.forEach(callbackFunction(currentValue, index, array), thisArg)
```