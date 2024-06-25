## 개요
- Math 객체의 메서드
- square(제곱) root(근)의 약자로 sqrt를 사용
- **음수가 아닌 숫자의 제곱근을 구한다**

## 기본형태
```javascript
Math.sqrt(x)
```

## 매개변수
'x' : 제곱근을 구할 숫자 (단, 음수가 아니어야함)

## 반환값
- 주어진 숫자의 제곱근
- 음수인 경우 : NaN (Not a Number)

## 사용법
```javascript
console.log(Math.sqrt(4));   // 2
console.log(Math.sqrt(9));   // 3
console.log(Math.sqrt(2));   // 1.4142135623730951
console.log(Math.sqrt(-1));  // NaN
console.log(Math.sqrt(0));   // 0
```
