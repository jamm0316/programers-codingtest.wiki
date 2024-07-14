## 개요
- 유사 배열 객체(array-like-object)나 반복 가능한 객체(iterable)를 얕게 복사하여 새로운 배열을 만듦.
- 얕은 복사 : 포인터를 복사하는 것으로 원 데이터의 값이 바뀌면 복사된 객체의 데이터 값도 함께 바뀜.(포인터를 복사했기 떄문)

## 기본형태
```javascript
Array.from(arrayLike[, mpaFn[, thisArg]])
```

## 매개변수
#### arrayLike
- 배열로 변환하고자 하는 유사 배열 객체나 반복 가능한 객체.
#### mapFn (option)
- 배열의 모든 용소에 대해 호출할 맵핑 함수.
#### thisArg (option)
- mapFn을 실행할 때 this로 사용할 값.

## 사용예
#### 문자열을 배열로 변환
```javascript
const str = 'hello';
const arr = Array.from(str);
console.log(arr); // ['h', 'e', 'l', 'l', 'o']
```
#### Set 객체를 배열로 변환
```javascript
const set = new Set([1, 2, 3]);
const arrFromSet = Array.from(set);
console.log(arrFromSet); // [1, 2, 3]
```
#### 맵핑 함수 사용
```javascript
const nums = [1, 2, 3];
const squared = Array.from(nums, x => x * 2);
console.log(squared); // [2, 4, 6]
```