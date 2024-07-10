## 개요
- 주어진 객체의 자체 열거 가능한 속성 키의 배열을 반환.
- 배열의 순서는 객체와 동일한 순서를 따름.

## 기본형태
```javascript
Object.keys(obj)
```

## 매개변수
#### obj
-  속성 이름을 얻고자 하는 객체

## 사용예
#### 사용 예제
```javascript
const person = {
    name: 'John',
    age: 30,
    profession: 'Developer'
};

const keys = Object.keys(person);
console.log(keys); // ["name", "age", "profession"]
```

#### 추가 예제
```javascript
const car = {
    brand: 'Toyota',
    model: 'Camry',
    year: 2020
};

console.log(Object.keys(car)); // ["brand", "model", "year"]
```