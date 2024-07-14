## 개요
- 배열의 각 요소를 순회하며 주어진 reducer 함수를 실행하고, 하나의 결과 값을 반환
- 배열을 하나의 값으로 줄이는 데 사용됨

## 기본형태
```javascript
array.reduce(callback(accumulator, currentValue, currentIndex, array), initialValue)
```

## 매개변수
#### callback : 배열의 각 요소에 대해 실행할 함수로 4가지 인수를 갖음.(accumulator, currentValue, currentIndex, array)
  - accumulator : 콜백 함수의 반환값을 누적하는 변수(초기값이 설정되면 그 값부터 시작, 설정되지 않으면 배열의 첫 번째 요소가 초기값으로 사용).
  - currnetValue : 현재 처리할 요소.
  - currentIndex (option) : 처리할 현재 요소의 인덱스. 초기값이 설정되면 0부터 시작하고, 그렇지 않으면 1부터 시작
  - array (option) : 초기값이 제공되지 않으면 배열의 첫 번째 요소가 초기값으로 사용되고, callbackㅎ 함수는 두 번째 요소부터 시작

## 사용예
#### 배열의 모든 요소 합
```javascript
const numbers = [1, 2, 3, 4, 5];

const sum = numbers.reduce((accumulator, currentValue) => {
  return accumulator + currentValue;
}, 0);

console.log(sum); // 출력: 15
```

#### 배열의 각 객체의 특정 속성값 합산
```javascript
const items = [
  { name: 'Apple', price: 100 },
  { name: 'Banana', price: 150 },
  { name: 'Cherry', price: 200 }
];

const totalPrice = items.reduce((accumulator, item) => {
  return accumulator + item.price;
}, 0);

console.log(totalPrice); // 출력: 450
```