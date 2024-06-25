# Math.min()
## 개요
- 주어진 숫자 들 중에서 가장 작은 값 반환
- 단, 배열은 해석하지 못하며 스프레드 연산자(...)를 통해 배열 전달 가능
## 기본형태
```javascript
let minimum = Math.min(value1, value2, ...);
```
## 매개변수
```value1, value2...``` 등 비교할 개별 숫자들 또는 스프레드 연산자를 통한 배열의 전달
## 사용법
```javascript
let minValue = Math.min(3, 1, 4, 1, 5);
console.log(minValue);  // 1

let array = [3, 1, 4, 1, 5];
let minFromArray = Math.min(...array);
console.log(minFromArray);  // 1
```

---

# Math.max
## 개요
- 주어진 숫자 들 중에서 가장 작은 큰 반환
- 단, 배열은 해석하지 못하며 스프레드 연산자(...)를 통해 배열 전달 가능
## 기본형태
```javascript
let minimum = Math.max(value1, value2, ...);
```
## 매개변수
```value1, value2...``` 등 비교할 개별 숫자들 또는 스프레드 연산자를 통한 배열의 전달
## 사용법
```javascript
let maxValue = Math.max(3, 1, 4, 1, 5);
console.log(maxValue);  // 5

let array = [3, 1, 4, 1, 5];
let maxFromArray = Math.max(...array);
console.log(maxFromArray);  // 5
```