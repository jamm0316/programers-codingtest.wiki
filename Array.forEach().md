## 개요
- 배열의 각 요소에 대해 제공된 callbackFunction을 한번씩 실행하는 javasrcipt 배열 메서드
- 배열에 대해 반복하면서(iterate) 요소에 대해 특정 작업을 수행할 때 유용

## 반환값
- callbackFuction에서 정의한 return값을 각각의 요소를 순환하며 반환
- [array.map()](https://github.com/jamm0316/programers-codingtest/wiki/Array.map()) 메서드와 다른 점은 단순히 값을 반환한다는 점이며, map()메서드는 배열을 반환한다.

## 기본형태
```javascript
Array.forEach(callbackFunction(currentValue, index, array), thisAgr)
```

## 매개변수
#### callbackFunction
- 각 요소에 대해 실행할 함수(3가지 인자 : currentValue, index, array)
    - **currnetValue** : 현재 처리 중인 요소
    - **index** : 현재 처리 중인 요소의 인덱스
    - **array** : forEach를 호출한 배열

#### thisArg(선택사항)
- callbackFunction을 사용할 때 this로 사용할 값
- 이 매개변수를 생략하면 'undefinded'가 사용됨

> [!tip]
> 매개변수를 생략하면, 단지 callbackFuction에 해당 인자값을 사용하지 않을 뿐 default된 값은 없다.

## 사용예
#### 예제 1: 기본 사용법
- 배열의 각 요소를 콘솔에 출력하는 예제입니다.

```javascript
const array = [1, 2, 3];
array.forEach((value, index) => {
    console.log(`Index: ${index}, Value: ${value}`);
});
// 출력:
// Index: 0, Value: 1
// Index: 1, Value: 2
// Index: 2, Value: 3
```

#### 예제 2: thisArg 사용
- thisArg를 사용하여 콜백 함수에서 this를 참조하는 예제입니다.

```javascript
const array = [1, 2, 3];
const obj = {
    multiplier: 2,
};

array.forEach(function(value, index) {
    console.log(`Index: ${index}, Value: ${value * this.multiplier}`);
}, obj);
// 출력:
// Index: 0, Value: 2
// Index: 1, Value: 4
// Index: 2, Value: 6
```

#### 예제 3: 요소 합산
- 배열의 요소를 합산하는 예제입니다.

```javascript
const array = [1, 2, 3];
let sum = 0;
array.forEach((value) => {
    sum += value;
});
console.log(sum); // 6
예제 4: 배열의 객체 속성 수정
배열의 각 객체에 속성을 추가하거나 수정하는 예제입니다.

javascript
코드 복사
const users = [
    { name: 'Alice' },
    { name: 'Bob' },
    { name: 'Charlie' }
];

users.forEach((user) => {
    user.isActive = true;
});

console.log(users);
// 출력:
// [
//     { name: 'Alice', isActive: true },
//     { name: 'Bob', isActive: true },
//     { name: 'Charlie', isActive: true }
// ]
```