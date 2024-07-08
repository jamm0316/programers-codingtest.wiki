startsWith() 메서드는 문자열이 특정 문자 또는 문자열로 시작하는지 확인할 때 사용됩니다. 이 메서드는 대소문자를 구분하며, 특정 위치에서부터 시작하는지 확인할 수도 있습니다.

개요
startsWith() 메서드는 주어진 문자열이 특정 문자열로 시작하는지를 확인하고, 그 결과를 boolean 값으로 반환합니다.

기본 형태
javascript
코드 복사
string.startsWith(searchString, position)
매개변수
searchString: 확인하려는 문자열. 필수 매개변수입니다.
position: 확인을 시작할 위치. 기본값은 0입니다. 선택적 매개변수입니다.
반환값
boolean: 주어진 문자열이 searchString으로 시작하면 true, 그렇지 않으면 false를 반환합니다.

사용 예시
javascript
코드 복사
// 기본 사용 예시
let str = "Hello, world!";
console.log(str.startsWith("Hello")); // true
console.log(str.startsWith("world")); // false

// 특정 위치에서 시작 확인
console.log(str.startsWith("world", 7)); // true

// 대소문자 구분
console.log(str.startsWith("hello")); // false
더 많은 예시
javascript
코드 복사
// 배열을 사용한 예시
let phoneNumbers = ["119", "97674223", "1195524421"];

phoneNumbers.sort();

for (let i = 0; i < phoneNumbers.length - 1; i++) {
    if (phoneNumbers[i + 1].startsWith(phoneNumbers[i])) {
        console.log(`"${phoneNumbers[i]}" is a prefix of "${phoneNumbers[i + 1]}"`);
    }
}

// 실행 결과:
// "119" is a prefix of "1195524421"