## 1. 개요
짧은 형태의 'if-else' 구문


## 2. 기본형태
```javascript
condition ? expressionTrue : expressionFalse;
```


## 3. 매개변수
### a. condition
if(condition) 의 역할을 하며, if의 조건을 나타낸다.

### b. expressionTrue
if 값이 ture일 때 즉, if return 값을 나타낸다

### c. expressionFalse
if 값이 false일때 즉, esle return 값을 나타낸다.


## 4. 사용예
```javascript
let stack = [];
return stack.length === 0 ? 1 : 0;  // return : 0

if (stack.length === 0) {
        return 1;
    } else {
        return 0;
    }  // return 0
```