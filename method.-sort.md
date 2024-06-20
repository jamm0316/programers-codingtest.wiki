Welcome to the solved-programers wiki!

sort 메소드는 오름차순, 내림차순으로 정렬할 때 쓰인다.
이때 오름차순 내림차순은 a-z 또는 숫자 순이다.
특이사항으로 a.length 처럼 리스트의 갯수를 세서 숫자로 정렬하거나, dict = {key : a, value : 1 ...} 일 때 a.value 처럼 딕셔너리 값을 기준으로 정렬할 수 있다.

<기본형태>
str.sort()

그러나 이러한 기본형태로 잘 쓰지 않는다. 이유는 임의 정렬되기 때문이다.

<오름차순, 내림차순>
1. 오름차순(1,2,3,4,....)
str.sort((a,b) => a-b)

2. 내림차순(10, 9, 8, 7 ...)
str.sort((a,b) => b-a)

여기서 =>는
str.sort((a,b) {
return a - b})를 의미한다. 