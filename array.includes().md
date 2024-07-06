## 1. 개요
- 배열안에 특정 요소가 포함되어 있는지 확인할 때 쓰는 메서드

## 2. 기본형태
```javascript
array.includes(valueToFind[, fromIndex])
```

## 3. 매개변수
### a. valueToFind
배열에서 찾고자하는 요소

### b. formIndex(선택)
검색을 시작할 인덱스, 기본값은 0, 음수를 입력하면 배열의 끝에서부터 적용됨  
예를들어 -1은 마지막 요소를 의미

## 4. 사용예
### a. 배열에 특정 값이 있는지 확인하는 예제
```javascript
const fruits = ['apple', 'banana', 'mango', 'orange'];

console.log(fruits.includes('banana'));  // 출력: true
console.log(fruits.includes('grape'));   // 출력: false
```

### b. fromIndex 매개변수를 사용하는 예제
```javascript
const fruits = ['apple', 'banana', 'mango', 'orange'];

console.log(fruits.includes('banana', 2));  // 출력: false
// 'banana'는 인덱스 1에 위치하지만, 검색이 인덱스 2부터 시작하므로 false를 반환합니다.

console.log(fruits.includes('orange', -1)); // 출력: true
// -1은 배열의 마지막 요소부터 검색을 시작하므로 'orange'를 찾을 수 있습니다.
```

### c. includes를 사용하여 배열에 특정 값이 포함되지 않은 경우 처리하는 예제
```javascript
const numbers = [1, 2, 3, 4, 5];
const i = 6;

if (!numbers.includes(i)) {
    console.log(`${i} is not in the array`);  // 출력: 6 is not in the array
}
```