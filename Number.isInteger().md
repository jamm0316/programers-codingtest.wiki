## 개요
- 주어진 함수가 정수인지 판별하는 함수
- ES6에 도입

## 기본형태
```javascript
Number.isInteger(value)
```

## 매개변수
- value : 정수인지 확인하는 값

## 반환 값
- value 가 정수인 경우 : ture
- value 가 정수가 아닌 경우 : false

## 사용법
```javascript
console.log(Number.isInteger(4));        // true
console.log(Number.isInteger(4.0));      // true
console.log(Number.isInteger(4.5));      // false
console.log(Number.isInteger('4'));      // false
console.log(Number.isInteger(NaN));      // false
console.log(Number.isInteger(Infinity)); // false
console.log(Number.isInteger(-4));       // true
```