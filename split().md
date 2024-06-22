문자열을 일정 패턴으로 list로 변환시켜주는 메서드

이 때, split(' ') 와 split('')은 다른의미를 갖는다.
split(' ') : 공백문자를 기준으로 문자열을 나눈 리스트를 생성

ex)
```javascript
let str = "hello world"
let char = str.split(' ')
console.log(char)  // ["hello", "world"]
```

split('') : 문자열을 문자단위(char)로 나눈 리스트를 생성

ex)
```javascript
let str = "hello world"
let char = str.split('')
console.log(char)  // ["h", "e", "l", "l", "o", " ", "w", "o", "r", "l", "d"]
```