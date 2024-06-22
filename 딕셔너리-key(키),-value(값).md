### 개요
- 딕셔너리는 key(키)와 value(값)을 갖는 객체 데이터 타입이다.

#### 활용예
##### key 출력하기
- 딕셔너리는 key에 상응하는 값을 불러올 수 있다.
- 이 처럼 ```dict[key]```를 입력해주는 것으로 값을 출력할 수 있다.
```javascript
dict = { name : "evan"
         age : 31 }
console.log(dict[name])  //"evan"
```
##### value 출력하기
- 일반적으로 함수를 만들어 value를 출력한다.
```javascript
dict = { name : "evan"
         age : 31 };

function find_key(dict, value) {
    for (let key in dict) {
        if (dict[key] === value) {
            return key;
            }
        }
     return null;
    }

console.log(find_key(dict, "evan"))  //출력 "name"
```