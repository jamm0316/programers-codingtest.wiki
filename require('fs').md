## 개요
- 내장모듈 : Node.js와 함께 제공되는 모듈로, 추가 설치 없이 사용 가능.
- 기능 : 파일 읽기, 쓰기, 삭제, 디렉토리 생성 등 파일 시스템과 관련된 다양한 작업을 수행할 수 있도록 함.

## 기본 형태
```javascript
const fs = requrie('fs');
```

## 주요함수
- fs.readFile(path, options, callback) : 파일을 비동기적으로 읽음.
- fs.writeFile(path, data, options, callback) : 파일을 비동기적으로 씀.
- fs.unlink(path, callback) : 파일을 비동기적으로 삭제.
- fs.readdir(path, callback) : 디렉토리 내용을 비동기적으로 읽음.
- fs.mkdir(path, options, callback) : 디렉토리를 비동기적으로 만듦

## 사용예
#### 파일 읽기 : fs.readFile()
```javascript
const fs = require('fs');

fs.readFile('example.txt', 'utf8', (err, data) => {
    if (err) {
        console.error(err);
        return;
    }
    console.log(data);
});
```
#### 파일 쓰기 : fs.writeFile()
```javascript
const fs = require('fs');

const content = 'This is some content to write to a file.';

fs.writeFile('example.txt', content, 'utf8', (err) => {
    if (err) {
        console.error(err);
        return;
    }
    console.log('File has been written');
});
```
#### 파일 삭제 : fs.unlink()
```javascript
const fs = require('fs');

fs.unlink('example.txt', (err) => {
    if (err) {
        console.error(err);
        return;
    }
    console.log('File has been deleted');
});
```