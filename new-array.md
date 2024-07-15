## 개요
- Array 생성자는 새로운 배열 객체를 생성하기 위해 사용됨.
- 배열은 순서가 있는 데이터 리스트를 저장하는 객체로, 다양한 데이터 타입의 요소들을 포함

## 기본형태
- Array 생성자는 두가지 기본형태로 사용가능
#### 1. 단일 숫자 매개변수로 호출 : 해당 숫자 길이의 배열 생성
    - 매개변수 없이 호출(빈 배열 생성)
#### 2. 여러 숫자 매개변수로 호출 : 제공된 매개변수를 요소로 포함하는 배열 생성

## 매개변수
- Array 생성자가 받을 수 있는 매개변수
#### 1. 숫자형 매개변수(length) : 배열의 길이 설정
#### 2. 여러 개의 매개변수(elelments) : 배열의 초기 요소 설정

## 사용예
#### 1. 빈 배열 생성
- 빈 배열을 생성할 때는 매개변수를 제공하지 않음.
```javascript
let emptyArray = new Array();
console.log(emptyArray); // []
```
#### 2. 길이를 지정하여 배열 생성
- 숫자형 매개변수를 제공하여 해당 길이의 배열을 생성.
- 생성된 배열의 각 요소는 undefined로 초기화
```javascript
let lengthArray = new Array(3);
console.log(lengthArray); // [undefined, undefined, undefined]
console.log(lengthArray.length); // 3
```
#### 3. 여러 요소를 포함하는 배열 생성
- 여러 개의 매개변수를 제공하여 배열의 초기 요소 설정
```javascript
let elementsArray = new Array(1, 2, 3);
console.log(elementsArray); // [1, 2, 3]
```