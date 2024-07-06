## 1. 개요
- 배열에 요소를 추가, 제거 또는 교체한다.
- 원래 배열을 직접 교체

## 2. 기본형태
```javascript
arr.splice(start, delectCount, item1, item2,...)
```

## 3. 매개변수
### a. strat  
배열에서 변경을 시작할 인덱스, **음수의 경우 배열의 끝에서부터 요소를 세기 시작**  
(일반적으로, javascript에서는 배열 인덱스로 음수를 사용하지 않는다. 그러나 위 메서드의 경우 이러한 기능을 제공하며 'splics', 'slice', 'substring'과 같은 함수가 음수 인덱스를 제공한다.)  

### b. delectCount  
배열에서 제거할 요소의 수, 0이면 아무것도 제거하지 않음  

### c. item1, item2...  
배열에서 추가할 요소, 아무것도 없으면 제거되기만 함  

## 4. 사용예
### a. 요소 제거
```javascript
let arr = ["a", "b", "c", "d", "e"];
let removed = arr.splice(2, 2);
console.log(arr); // ["a", "b", "e"]
console.log(removed); // ["c", "d"]
```

### b. 요소 추가
```javascript
let arr = ["a", "b", "e"];
arr.splice(2, 0, "c", "d");
console.log(arr); // ["a", "b", "c", "d", "e"]

### c. 요소 교체
```javascript
let arr = ["a", "b", "x", "y", "e"];
arr.splice(2, 2, "c", "d");
console.log(arr); // ["a", "b", "c", "d", "e"]
```

### d. 음수 인덱스 사용
```javascript
let arr = ["a", "b", "c", "d", "e"];
arr.splice(-2, 1);
console.log(arr); // ["a", "b", "c", "e"]
```

### e. 모든 요소 제거
```javascript
let arr = ["a", "b", "c", "d", "e"];
arr.splice(0, arr.length);
console.log(arr); // []
```