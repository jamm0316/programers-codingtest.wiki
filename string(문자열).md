### 개요
- 문자열은 불변 객체(immutable Object)이다.
- 따라서 데이터에 저장된 문자열은 수정이 불가하다.

#### 특이사항
- 그러나 +=를 통해 새로운 문자열 생성이 가능하다

#### 구동방식
- 문자열을 선언된 변수에 할당하면 문자열이 저장된 주소를 변수에 할당한다.
- 따라서 다른 문자열을 변수에 할당하면, 문자열 자체가 바뀌는 것이 아니라 데이터의 주소가 바뀌는 것임.
- **즉, 문자열은 불변이기에 바뀌지 않고, 주소만 바뀜**
- 주소가 할당되지 않는 데이터들은 추후 자바스크립트 가비지 컬렉터(JavaScript Garbage Collector)에 의해 삭제된다.

#### 예시
```javascript
// ex) +=로 새로운 문자열 만들기
str_1 = 'hello world'       //'hello world'라는 데이터가 저장된 주소를 str_1에 할당
str_2 = 'my name is evan'   //'my name is evan' 라는 데이터가 저장된 주소를 str_2에 할당

str_1 += str_2      // 기존 str_1('hello world'를 가리키는 주소)에 할당된 주소가 새로운 문자열의 주소로 대체
console.log(str_1)  // 출력값 : hello world my name is evan
```