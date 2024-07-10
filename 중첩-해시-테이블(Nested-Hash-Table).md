## 개요
- 해시 테이블의 특징은 고유한 key에 상응하는 value 값을 갖는 것 이다 => {key : value}
- 이 중 value값을 원시 데이터(ex. number, string, boolean 등)가 아닌 객체 데이터(array, object 둥)로 받는 것을 중첩 해시 테이블 이라 한다.

## 기본형태
- 형태 세분화
  - hash_table {} 안에 key - value
  - key는 string형태의 원시 데이터, value는 배열 [] 형태의 객체 데이터를 갖음
  - value는 hash_table {}의 연속인 배열의 형태로 구성
```javascript
nested_hash_table = {
    calssic: [
        { id: 0, play: 500 },
        { id: 2, play: 150 },
        { id: 3, play: 800 }
    ],
    pop: [
        { id: 1, play: 600 },
        { id: 4, play: 2500 }
    ]
};
```

## 코드 작성 예
```javascript
const genres = ["classic", "pop", "classic", "classic", "pop"];
const plays = [500, 600, 150, 800, 2500];

const nested_hash_table = {};

genres.forEach((genre, index) => {
    if (!nested_hash_table[genre]) {
        nested_hash_table[genre] = [];
    }
    nested_hash_table[genre].push({id : index, play: plays[index]});
});

```

> [!warning]
> nested_hash_table[genre]는 배열형태의 값([])을 갖으므로, push함수를 사용하여 프로퍼티를 추가한다.