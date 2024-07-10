## 개요
- Object는 javascript에서 객체를 생성하고 조작하는데 사용되는 빌트인 함수
- 객체는 키-값 쌍의 집합으로 구성되며, 데이터와 메서드를 그룹화 하는데 유용
- Object는 정적메서드 제공으로 객체 조작가능

## 주요메서드
### [Object.keys(obj)](https://github.com/jamm0316/programers-codingtest/wiki/Object.keys())
- 객체의 열거 가능한 속성 이름(key)을 배열([])로 반환.
```javascript
const person = { name: 'Alice', age: 25 };
console.log(Object.keys(person)); // ["name", "age"]
```
### Object.values(obj)
- 객체의 열거 가능한 속성 값(value)을 배열([])로 반환
```javascript
const person = { name: 'Alice', age: 25 };
console.log(Object.values(person)); // ["Alice", 25]
```
### Object.entries(obj)
- 객체의 열거 가능한 속성 키-값 쌍을 배열([])로 반환
```javascript
const person = { name: 'Alice', age: 25 };
console.log(Object.entries(person)); // [["name", "Alice"], ["age", 25]]
```
### Object.assign(target, ...sources)
- 하나 이상의 출처 객체로부터 대상 객체로 속성을 복사
```javascript
const target = { a: 1 };
const source = { b: 2 };
Object.assign(target, source);
console.log(target); // { a: 1, b: 2 }
```
### Object.create(proto, [propertiesObject])
- 주어진 프로토타입 객체와 속성으로 새 객체를 만듦
```javascript
const proto = { greet: function() { return 'Hello'; } };
const obj = Object.create(proto);
console.log(obj.greet()); // "Hello"
```
### Object.freeze(obj)
- 객체를 동결하여 수정할 수 없도록 함
```javascript
const obj = { name: 'Alice' };
Object.freeze(obj);
obj.name = 'Bob';
console.log(obj.name); // "Alice"
```
### Object.seal(obj)
- 객체를 밀봉하여 속성 추가/삭제를 막음
```javascript
const obj = { name: 'Alice' };
Object.seal(obj);
obj.age = 25;
console.log(obj.age); // undefined
```
### Object.getOwnPropertyDescriptor(obj, prop)
- 객체의 특정 속성에 대한 속성 설명자를 반환
```javascript
const obj = { name: 'Alice' };
const descriptor = Object.getOwnPropertyDescriptor(obj, 'name');
console.log(descriptor); // { value: 'Alice', writable: true, enumerable: true, configurable: true }
```
### Object.getPrototypeOf(obj)
- 객체의 프로토타입을 반환
```javascript
const proto = {};
const obj = Object.create(proto);
console.log(Object.getPrototypeOf(obj) === proto); // true
```
### Object.is(value1, value2)
- 두 값이 동일한지 비교
```javascript
console.log(Object.is('foo', 'foo')); // true
console.log(Object.is({}, {})); // false
```