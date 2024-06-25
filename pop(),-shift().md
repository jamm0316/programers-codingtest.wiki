# pop()
## 개요
- 배열의 마지막 요소를 추출하고, 그 값을 반환
- 원래 배열에서 마지막 요소는 추출되었으므로 제거됨
## 기본형태
```javascript
let arr = [1, 2, 3, 4]
let lastElement = arr.pop()  // 4
```
## 매개변수
없음

## 사용법
```javascript
let myArray = [1, 2, 3, 4, 5];
let lastElement = myArray.pop();
console.log(lastElement);  // 5
console.log(myArray);      // [1, 2, 3, 4]
```

---

# shift()
## 개요
- 배열의 맨 첫번째 요소를 추출하고, 그 값을 반환
- 맨 첫번째 요소를 추출하였으므로 값 제거
## 기본형태
```javascript
let arr = [1, 2, 3, 4]
let lastElement = arr.shift()  // 1
```
## 사용법
```javascript
let myArray = [1, 2, 3, 4, 5];
let firstElement = myArray.shift();
console.log(firstElement);  // 1
console.log(myArray);       // [2, 3, 4, 5]
```