## 개요
- Node.js에서 모듈을 불러오는데 사용
- 파일, 내장 모듈, npm 패키지를 가져올 수 있는 기능 제공
- CommonJS모듈 시스템의 일부로, 모듈을 가져오고 내보내는 방법을 제공

## 기본형태
```javascript
const module = require('module-name');
```

## 매개변수
- module-name : 불로오고자 하는 모듈의 이름 또는 파일 경로 입력.
  - 내장 모듈 : Node.js에 기본 포함된 모듈 이름 (예 : 'fs', 'http').
  - 파일 모듈 : 현재 프로젝트의 파일 시스템에 있는 파일 경로. 파일 경로는 상대 경로나 절대 경로를 사용할 수 있음. (예 : '/myModule', '../utils/helpers').
  - npm 패키지 : npm 레지스트리에서 설치된 패키지 이름 (예 : 'express', 'lodash').

## 사용예
#### 1. 내장 모듈 불러오기
```javascript
const fs = require('fs');

// 파일 읽기 예제
fs.readFile('example.txt', 'utf8', (err, data) => {
    if (err) {
        console.error(err);
        return;
    }
    console.log(data);
});
```
#### 2.파일 모듈 불러오기

math.js 파일 내용:
```javascript
function add(a, b) {
    return a + b;
}

module.exports = {
    add,
};
```
main.js 파일 내용:
```javascript
const math = require('./math');

const sum = math.add(2, 3);
console.log(sum);  // 출력: 5
```
#### 3. npm 패키지 불러오기
```javascript
const _ = require('lodash');

const numbers = [1, 2, 3, 4];
const doubled = _.map(numbers, (num) => num * 2);
console.log(doubled);  // 출력: [2, 4, 6, 8]
```