> [!tip]
> 스프레드 연산자가 메서드와 함께 쓰일 때는 제일 마지막에 스프레드 연산자가 실행된다.  
> ex) [해시 / 베스트앨범 문제](https://github.com/jamm0316/programers-codingtest/blob/main/lv.3/%ED%95%B4%EC%8B%9C/%EB%B2%A0%EC%8A%A4%ED%8A%B8%EC%9D%8C%EB%B0%98/best_album.js)  
> ```javascript
> let result = [...sortedSongTable].slice(0,2).map(song => song.id)
> ```
> 위 예제의 경우 sortedSongTable의 0~1까지의 요소를 찾고, 요소중 song.id값을 반환한 후, 이를 스프레드 하는 순서로 진행된다.

## 1. 개요
스프레드 연산자는 배열이나 객체를 펼쳐서 나열하거나 복사하는데 사용.

## 2. 기본형태
세 개의의 점(...)으로 이루어져있으며, 배열이나 객체의 요소를 개별적으로 나열하거나 복사할 때 사용.

## 3. 배열에서의 스프레드 연산자 사용 예시
### a. 배열 복사
```javascript
let array1 = [1, 2, 3];
let array2 = [...array1];
console.log(array2);  // 출력: [1, 2, 3]
```

### b. 배열 병합
```javascript
let array1 = [1, 2, 3];
let array2 = [4, 5, 6];
let mergedArray = [...array1, ...array2];
console.log(mergedArray);  // 출력: [1, 2, 3, 4, 5, 6]
```

### c. 배열의 중복 제거
```javascript
let array = [1, 2, 2, 3, 4, 4, 5];
let uniqueArray = [...new Set(array)];
console.log(uniqueArray);  // 출력: [1, 2, 3, 4, 5]
```

## 4. 객체에서의 스프레드 연산자 사용 예시
### a. 객체 복사
```javascript
let obj1 = { a: 1, b: 2 };
let obj2 = { ...obj1 };
console.log(obj2);  // 출력: { a: 1, b: 2 }
```

### b. 객체 병합
```javascript
let obj1 = { a: 1, b: 2 };
let obj2 = { c: 3, d: 4 };
let mergedObj = { ...obj1, ...obj2 };
console.log(mergedObj);  // 출력: { a: 1, b: 2, c: 3, d: 4 }
```