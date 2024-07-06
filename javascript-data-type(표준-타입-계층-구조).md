## 1. 원시 타입 (Primitive Types)
String: 문자열  
Number: 숫자  
Boolean: 불리언 (true 또는 false)  
Null: null 값  
Undefined: 정의되지 않은 값  
Symbol: 고유한 식별자를 만들기 위한 값 (ES6에서 추가)  
BigInt: 임의의 정밀도로 정수를 표현하기 위한 값 (ES2020에서 추가)  


## 2. 객체 타입 (Object Types)
객체 타입은 보다 복잡한 데이터 구조를 나타내며, 함수, 배열, 날짜, 정규 표현식, 맵, 세트 등 다양한 타입을 포함합니다.  
  
Object: 일반적인 객체  
Array: 배열  
Function: 함수  
Date: 날짜  
RegExp: 정규 표현식  
Map: 키-값 쌍의 집합  
Set: 고유한 값의 집합  
WeakMap: 가비지 컬렉션을 고려한 키-값 쌍의 집합  
WeakSet: 가비지 컬렉션을 고려한 고유한 값의 집합  
Error: 예외 처리에 사용되는 에러 객체  

## 예시로 보는 JavaScript의 타입 계층 구조
```javascript
// 원시 타입
let str = "Hello, World!";   // String
let num = 42;                // Number
let bool = true;             // Boolean
let nothing = null;          // Null
let notDefined;              // Undefined
let uniqueId = Symbol('id'); // Symbol
let bigIntNum = BigInt(1234567890123456789012345678901234567890); // BigInt

// 객체 타입
let obj = { name: "Alice", age: 25 };           // Object
let arr = [1, 2, 3, 4, 5];                      // Array
let func = function() { console.log("Hello"); };// Function
let date = new Date();                          // Date
let regex = /ab+c/;                             // RegExp
let map = new Map();                            // Map
let set = new Set();                            // Set
let weakMap = new WeakMap();                    // WeakMap
let weakSet = new WeakSet();                    // WeakSet
let error = new Error("Something went wrong");  // Error
```