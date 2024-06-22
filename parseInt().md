### 기본값
```parseInt(string, radix)```
* string = 문자열 : 숫자를 포함한 문자열, 공백은 자동 제거
  radix = 진수 : 기본적으로 10진수
(* 은 필수)
---
1. 개요 : 문자열을 '정수'로 반환하는 함수
2. 용도 : 두번째 인수로 진수를 받아 해당 진수로 숫자 변환 가능
3. 방법 : 문자 처음부터 변환할 수 없는 문자가 나올 때 까지 변환을 진행하다 변환할 수 없는 문자 이후는 무시됨.
4. 결과 : 정수 값 또는 변환할 수 없는 경우 NaN을 반환
---
### 사용예
#### 기본 사용법
```javascript
// 기본 사용법: 10진수로 변환
console.log(parseInt("123")); // 123

// 진수 지정: 2진수로 변환
console.log(parseInt("1010", 2)); // 10

// 진수 지정: 16진수로 변환
console.log(parseInt("1A", 16)); // 26
```
#### 공백 제거
```javascript
// 문자열 앞뒤의 공백은 무시됩니다
console.log(parseInt("  123  ")); // 123
```
#### 잘못된 진수 처리
```javascript
// 잘못된 진수는 NaN을 반환합니다
console.log(parseInt("123", 37)); // NaN
```
#### 자동 진수 추론 (비권장)
```javascript
// "0x"로 시작하는 경우 16진수로 해석
console.log(parseInt("0x1A")); // 26

// "0"으로 시작하는 경우 (비권장)
console.log(parseInt("010")); // 8 (과거에는 8진수로 해석)
console.log(parseInt("010", 10)); // 10 (10진수로 명시적으로 지정)
```