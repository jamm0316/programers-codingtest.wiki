### 기본값
```Number(value);```
* value : 문자열, 부울, null, undefined, 객체 등 다양한 타입이 인자가됨
---
1. 개요 : 하나의 인수를 받고 숫자로 변환할 수 있는 경우 숫자로 변환
2. 동작방식
  a. 문자열 : 숫자로 해석될 수 있는 문자열을 숫자로 변환, 그렇지 않은 문자열은 NaN반환
  b. 부울값 : true = 1, false = 0 로 반환
  c. null : 0으로 반환
  d. undefinded : NaN 반환
  e. 객체 : 일반적으로 NaN 반환, 그러나 value가 toString, valueOf 메서드를 통해 숫자로 변환될 수 있으면 숫자로 변환
---
### 사용예
#### 문자열을 숫자로 변환
```javascript
console.log(Number("123")); // 123
console.log(Number("123.45")); // 123.45
console.log(Number("123abc")); // NaN
console.log(Number("")); // 0
console.log(Number(" ")); // 0
```
#### 부울 값을 숫자로 변환
```javascript
console.log(Number(true)); // 1
console.log(Number(false)); // 0
```
#### null을 숫자로 변환
```javascript
console.log(Number(null)); // 0
```
#### undefined를 숫자로 변환
```javascript
console.log(Number(undefined)); // NaN
```
#### 객체를 숫자로 변환
```javascript
console.log(Number({})); // NaN
console.log(Number({value: 42})); // NaN
```
```javascript
// 객체가 `toString` 또는 `valueOf` 메서드를 통해 숫자로 변환될 수 있는 경우
let obj = {
  valueOf: function() {
    return 42;
  }
};
console.log(Number(obj)); // 42
```
#### 배열을 숫자로 변환
```javascript
console.log(Number([1, 2, 3])); // NaN
console.log(Number([10])); // 10
console.log(Number([])); // 0
```