## 개요
- 문자열은 불변 객체(immutable Object)이다.
- 따라서 데이터에 저장된 문자열은 수정이 불가하다.

### 특이사항
- 그러나 +=를 통해 새로운 문자열 생성이 가능하다

### 구동방식
- 문자열을 선언된 변수에 할당하면 문자열이 저장된 주소를 변수에 할당한다.
- 따라서 다른 문자열을 변수에 할당하면, 문자열 자체가 바뀌는 것이 아니라 데이터의 주소가 바뀌는 것임.
- **즉, 문자열은 불변이기에 바뀌지 않고, 주소만 바뀜**
- 주소가 할당되지 않는 데이터들은 추후 자바스크립트 가비지 컬렉터(JavaScript Garbage Collector)에 의해 삭제된다.

### 예시
```javascript
// ex) +=로 새로운 문자열 만들기
str_1 = 'hello world'       //'hello world'라는 데이터가 저장된 주소를 str_1에 할당
str_2 = 'my name is evan'   //'my name is evan' 라는 데이터가 저장된 주소를 str_2에 할당

str_1 += str_2      // 기존 str_1('hello world'를 가리키는 주소)에 할당된 주소가 새로운 문자열의 주소로 대체
console.log(str_1)  // 출력값 : hello world my name is evan
```

---

## 문자열 (String)의 속성과 메서드

### length
- 문자열의 길이를 나타내는 속성.
```javascript
const str = "hello";
console.log(str.length); // 5
```
### charAt()
- 특정 인덱스에 있는 문자를 반환.
```javascript
const char = str.charAt(1);
console.log(char); // "e"
```
### concat()
- 두 개 이상의 문자열을 연결.
```javascript
const newStr = str.concat(" world");
console.log(newStr); // "hello world"
```
### includes()
- 문자열에 특정 문자열이 포함되어 있는지 확인.
```javascript
const hasHello = str.includes("ell");
console.log(hasHello); // true
### indexOf()
- 문자열에서 특정 문자열을 찾고, 해당 문자열의 첫 번째 인덱스를 반환. 문자열이 없으면 -1을 반환.
```javascript
const index = str.indexOf("l");
console.log(index); // 2
```
### substring()
- 문자열의 일부를 반환.
```javascript
const substr = str.substring(1, 4);
console.log(substr); // "ell"
```
### slice()
- 문자열의 일부를 반환.
```javascript
const slicedStr = str.slice(1, 4);
console.log(slicedStr); // "ell"
```
### toLowerCase()
- 문자열을 소문자로 변환.
```javascript
const lowerStr = str.toLowerCase();
console.log(lowerStr); // "hello"
```
### toUpperCase()
- 문자열을 대문자로 변환.
```javascript
const upperStr = str.toUpperCase();
console.log(upperStr); // "HELLO"
```
### replace()
- 문자열 내의 특정 문자열을 다른 문자열로 교체.
```javascript
const newStr = str.replace("ell", "ipp");
console.log(newStr); // "hippo"
```
### split()
- 문자열을 특정 구분자로 분할하여 배열로 반환.
```javascript
const splitStr = str.split("e");
console.log(splitStr); // ["h", "llo"]
```

### [startsWith()](https://github.com/jamm0316/programers-codingtest/wiki/string.startsWith())
- 문자열이 특정 문자 또는 문자열로 시작하는지 확인할 때 사용. 이 메서드는 대소문자를 구분하며, 특정 위치에서부터 시작하는지 확인할 수도 있음.  
그 결과를 boolean 값으로 반환합니다.

```javascript
let str = "Hello, world!";
console.log(str.startsWith("Hello")); // true
console.log(str.startsWith("world")); // false
```