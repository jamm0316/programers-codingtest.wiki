### 개요
- 정규식을 사용하면 특정 패턴의 문자를 쉽게 찾아낼 수 있다.

### 사용법
RegExp 객체 사용:
```javascript
const regex = new RegExp('pattern', 'flags');
```
리터럴 표기법 사용:
```javascript
const regex = /pattern/flags;
```
여기서 pattern은 정규식 패턴을 의미하고, flags는 정규식에 대한 옵션(플래그)을 설정. 일반적인 플래그는 다음과 같다:

g: 전체 문자열에서 모든 패턴을 찾음 (global)
i: 대소문자 구분 안 함 (ignore case)
m: 여러 줄에 걸쳐 패턴을 찾음 (multiline)

---

### 기초 명령어
- 기초 명령어
    - . : 임의의 한 문자 (줄 바꿈 문자를 제외한)
    - \d : 숫자 (0-9)
    - \D : 숫자가 아닌 문자
    - \w : 영문자, 숫자, 밑줄 (alphanumeric + underscore)
    - \W : 영문자, 숫자, 밑줄이 아닌 문자
    - \s : 공백 문자 (space, tab 등)
    - \S : 공백 문자가 아닌 문자
    - \b : 단어 경계 (word boundary)
    - \B : 단어 경계가 아닌 부분
- 문자 클래스
    - [abc] : a, b, c 중 하나의 문자
    - [^abc] : a, b, c를 제외한 문자
    - [a-z] : a부터 z까지의 문자 (소문자)
    - [A-Z] : A부터 Z까지의 문자 (대문자)
    - [0-9] : 0부터 9까지의 숫자
- 반복
    - '*' : 0회 이상 반복
    - '+' : 1회 이상 반복
    - '?' : 0회 또는 1회 반복
    - {n} : 정확히 n회 반복
    - {n,} : 최소 n회 이상 반복
    - {n,m} : 최소 n회에서 최대 m회 반복
- 앵커
    - '^' : 문자열의 시작
    - '$' : 문자열의 끝
- 그룹화와 캡처
    - (abc) : abc와 일치하는 부분을 그룹화
    - (?:abc) : 캡처하지 않는 그룹화
    - (?<name>abc) : 이름 있는 캡처 그룹 (ES6+)

#### 임의의 한 문자 찾기
```javascript
const regex = /.a/;
console.log(regex.test("cat")); // true
```
#### 숫자 찾기
```javascript
const regex = /\d+/;
console.log(regex.test("12345")); // true
```
#### 단어 경계 찾기
```javascript
const regex = /\bword\b/;
console.log(regex.test("word boundary")); // true
```
#### 문자 클래스 사용
```javascript
const regex = /[a-zA-Z]/;
console.log(regex.test("abcDEF")); // true
```
#### 반복 사용
```javascript
const regex = /\d{2,4}/;
console.log(regex.test("123")); // true (2-4 자리 숫자)
```
#### 그룹화와 캡처
```javascript
const regex = /(abc)+/;
console.log(regex.test("abcabc")); // true
```

---

### 정규식으로 사용할 수 있는 함수(예)
#### 예제 1: 문자열에서 패턴 찾기
```javascript
const str = "Hello, world!";
const regex = /world/;
const result = regex.test(str);
console.log(result); // true
```
#### 예제 2: 문자열에서 모든 패턴 찾기
```javascript
const str = "The rain in Spain stays mainly in the plain.";
const regex = /ain/g;
const result = str.match(regex);
console.log(result); // ["ain", "ain", "ain"]
```
#### 예제 3: 문자열에서 패턴 교체하기
```javascript
const str = "Hello, world!";
const regex = /world/;
const newStr = str.replace(regex, "JavaScript");
console.log(newStr); // Hello, JavaScript!
```
#### 예제 4: 문자열 분할하기
```javascript
const str = "one, two, three";
const regex = /,\s*/;
const result = str.split(regex);
console.log(result); // ["one", "two", "three"]
```