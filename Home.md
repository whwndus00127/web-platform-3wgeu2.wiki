# 학습내용
 학습하면서 새로 알아가게 된 것들, 복습이 필요한 내용들을 정리하였습니다.
<hr>

 ## 선택자 (selector)

 * 선택자 ID
    * ID는 #을 이용하여 정의
    * ID는 고유성을 가지므로 한 문서에 한번만 사용

   적용예시 :
   <pre><code>#id { color: red; background-color: yellow; }</code></pre>
    

 * 선택자 CLASS
    * CLASS는 ID와 다르게 여러개 사용 가능
    * 스타일 적용 우선순위는 ID에 밀림

   적용예시 :
   <pre><code>.classname { color: red; background-color: yellow; }</code></pre>

<details>
<summary>접기/펼치기 버튼</summary>
<div markdown="1">

 |선택자 종류|선택자 형태|선택자 예|설명|
|----|----|----|--------|
|전체선택자|*|*|HTML 페이지 내부의 모든 태그 선택
|태그선택자|태그|h1|특정 태그를 선택
|ID선택자|#아이디|#abcd|아이디속성을 가지고 있는 태그를 선택
|CLASS선택자|.클래스|.abcd|클래스속성을 가지고 있는 태그를 선택
|후손선택자|선택자A 선택자B|header h1|선택자 A의 후손에 위치하는 선택자B 선택
|자손선택자|선택자A > 선택자B|body > div|선택자A의 자손에 위치하는 선택자B 선택
|속성선택자|선택자[속성=값]|input[type=text]|속성 안의 값이 특정 값과 같은 객체 선택
||선택자[속성~=값]|div[class~=abc]|속성 안의 값이 특정 값을 단어로 포함하는 태그 선택
||선택자[속성!=값]|div[class!=abc]|속성 안의 값이 특정 값을 단어로 포함하지 않는 태그 선택
||선택자[속성^=값]|div[class^=abc]|속성 안의 값이 특정 값으로 시작하는 태그 선택
||선택자[속성$=값]|div[class$=abc]|속성 안의 값이 특정 값으로 끝나는 태그 선택
||선택자[속성*=값]|div[class*=abc]|속성 안의 값이 특정 값을 포함하는 태그 선택
|구조선택자|선택자:first-child|td:first-child|첫번째 위치하는 자손 선택
||선택자:nth-child(수열)|td:nth-child(0)|앞에서 수열 번째에 있는 자손을 선택
||선택자:nth-last-child|td:nth-last-child|뒤에서 수열 번째에 있는 자손을 선택
||선택자:first-of-type|td:first-of-type|형제 관계 중에서 첫번째로 등장하는 특정 태그를 선택
||선택자:last-of-type|td:last-of-type|형제 관계 중에서 마지막으로 등장하는 특정 태그를 선택
||선택자:nth-of-type(수열)|td:nth-of-type(2n+1)|형제 관계중 앞에서 수열번째로 등장하는 태그를 선택
||선택자:nth-last-of-type(수열)|td:nth-last-of-type(2n+1)|형제 관계중 뒤에서 수열번째로 등장하는 태그를 선택


</div>
</details>

 ## 선택자 우선순위

 * ID > CLASS > 태그

 ## Javascript 식별자 적합 / 부적합

 * 6num -- 숫자가 맨앞에 올 수 없음
 * if -- 예약어 if 사용 부적합
 * %num -- % 사용 부적합
 * _num -- 사용은 가능하나 맨앞에 _가 오는 것은 권하지 않음
 * bar, Bar -- 서로 다른 식별자임

 ## Javascript 지역변수 / 전역변수

 * 지역변수 -- 함수 안에서 var 키워드로 선언, 선언된 함수 내에서 사용
 * 전역변수 -- 함수 밖에서 선언되거나 함수 내에서 var 키워드 없이 선언 (프로그램 전역에서 사용가능)





