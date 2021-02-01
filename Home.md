# 학습내용
 학습하면서 새로 알아가게 된 것들, 복습이 필요한 내용들을 정리하였습니다.
<hr>

<details>
<summary>CSS</summary>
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
<summary>선택자 목록</summary>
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

</details>

<details>
<summary>Javascript</summary>
<hr>

<details>
<summary>Javascript 변수</summary>

 ## Javascript 식별자 적합 / 부적합

 * 6num -- 숫자가 맨앞에 올 수 없음
 * if -- 예약어 if 사용 부적합
 * %num -- % 사용 부적합
 * _num -- 사용은 가능하나 맨앞에 _가 오는 것은 권하지 않음
 * bar, Bar -- 서로 다른 식별자임

 ## Javascript 지역변수 / 전역변수

 * 지역변수 -- 함수 안에서 var 키워드로 선언, 선언된 함수 내에서 사용
 * 전역변수 -- 함수 밖에서 선언되거나 함수 내에서 var 키워드 없이 선언 (프로그램 전역에서 사용가능)

 ## 변수 선언 방식

 * var - 변수를 재선언 및 재할당을 할 수 있다. [사용 권장 안함]
 * let - 변수를 재할당만 할 수 있다. [특정 상황에서 사용]
 * const - 변수를 재선언 하거나 재할당 할 수 없다.

 ## 변수 선언 시 주의사항

 * 실제로 의미하는 것과 비슷한 변수 이름을 설정하는 것이 좋다.
 * 변수 종류에 차이점이 있으므로 신중히 선언한다.
 * 가급적 소문자로 시작하여 대문자를 하나씩 넣어주는 것이 바람직하다. ex)myTable

</details>

<details>
<summary>Javascript 함수</summary>

## 문자열과 배열 함수

 * 문자열과 배열에서 사용 가능한 함수 목록
 
 * 알아두면 유용하게 사용할 수 있다.

<details>
<summary>접기/펼치기 버튼</summary>
<div markdown="1">

 |문자열 / 배열|함수 이름|설명|
|----|----|--------|
|문자열|string.indexOf("찾을문자");|문자열의 왼쪽부터 시작하여 찾을 문자와 일치하는 최초의 문자를 반환
|문자열|string.replace("찾을문자", "치환할문자");|특정 문자열을 찾아서 치환
|문자열|string.substring(시작n, 종료n);|시작지점과 종료지점을 정하여 문자열을 반환
|문자열|string.split("자를구간");|문자열을 자르고 앞 뒤의 문자열을 배열로 반환
|문자열|toLowerCase(), toUpperCase()|문자열을 소문자로 바꾸거나 대문자로 반환
|문자열|string.concat("합칠문자");|문자열을 특정 문자열과 합침
|문자열|string.trim();|문자열 양쪽 끝에 공백을 제거함
|문자열|string.length;|문자열의 전체 길이에 대한 속성 값을 반환
|배열|array[].toString();|배열을 문자열로 변경
|배열|array[].push('1','2');|배열에 새로운 요소를 추가함
|배열|array[].pop();|배열의 요소를 제거함
|배열|array[].unshift(); / shift();|배열의 요소를 앞에서 부터 추가 / 제거
</div>
</details>

 ## Javascript에서 html의 태그를 생성하는 방법

 <pre><code>const result = document.createElement('p');  
result.innerHTML="Hello!";  
document.body.appendChild(result);</code></pre>
 * const i = document.createElement('tag'); - 변수를 선언하고 생성할 태그를 입력
 * i.innerHTML="Hello!"; - 태그에 들어갈 값 대입
 * document.body.appendChild(i); - 값이 들어간 태그를 어디에 붙일지 결정

 ## 랜덤 함수

 <pre><code>Math.floor(Math.random()*100)+1;</code></pre>
 * 1 ~ 100개의 랜덤 숫자 입력
 * *100은 0에서 99까지의 100개가 출력되는 의미이므로 마지막에 1을 더해준다.

 ## 함수의 매개변수 지정 및 전달

 <pre><code>function random_Item(space, range) {
    item[space] = Math.floor(Math.random()*range);
}

random_Item(1, 40000000);

결과 : item[1] = Math.floor(Math.random()*40000000);</code></pre>
 
 * 매개변수를 지정하여 함수를 생성하면 복잡한 수식 없이 데이터를 삽입하여 간단히 만들 수 있다.

## 일정 시간마다 코드를 반복하는 방법

 <pre><code>setInterval(function() {
반복할 코드;}, 1000 = 1s);</code></pre>
 
 * setInterval 함수를 이용하면 원하는 코드를 일정 시간마다 반복할 수 있다.

## setInterval 코드를 중지하는 방법

 <pre><code>clearInterval(setInterval 변수);</code></pre>
 
 * clearInterval를 사용하면 반복중이던 행동을 중지할 수 있다.

## window.onload

<pre><code>window.onload = function() { 실행할 함수 }</code></pre>

* 페이지가 전부 로드되어야 스크립트를 실행할 수 있도록 하는 기능

</details>

<details>
<summary>Javascript 객체</summary>

## 객체의 개념 및 사용 예

* 객체는 이름과 값으로 구성된 프로퍼티의 정렬되지 않은 집합

* 쉽게 말하자면 객체는 하나의 변수지만 배열과 유사하게 여러 자료가 들어있다.

<pre><code>ver person = {
 name : "조주연",
 birthday : 0428,
 Tel : "010-4779-5783"
};

person.name // 조주연
person.Tel // 010-4779-5783</code></pre>


## 객체에 접근하는 방법

 <pre><code>Object.keys(obj); // 키가 담긴 배열을 반환
Object.values(obj); // 값이 담긴 배열을 반환
Object.entries(obj); // key value 동시 반환</code></pre>

## 객체 복사

<pre><code>const copiedKey = Object.assign({}, key);</code></pre>

* key 객체의 모든 키, 요소를 copiedKey에 복제한다


## 객체의 일부 데이터를 출력하는 방법 [map]

<pre><code>var result = copiedKey.map (obj => {return {rank : obj.rank, company : obj.company}})</code></pre>

* copiedKey 객체의 데이터를 rank, company로 한정하여 result로 새로운 배열을 반환

## 객체의 특정 데이터를 제외하고 생성하는 방법

<pre><code> var result = copykey.map(obj => {
       for(k in obj){
         if(k.includes('pq_')){
           delete obj[k]
          }
        }
      return obj
      })</code></pre>

* map 메소드를 사용하여 'pq_' 문자가 들어간 데이터는 모두 제거하고 생성한다.

</details>

<details>
<summary>Javascript 메소드</summary>


## filter() 메소드

<pre><code>const result = words.filter(word => word.length > 6);
console.log(result); // word 배열 중 텍스트의 길이가 6개를 초과하는 배열을 반환</code></pre>


## toString()

<pre><code>key.telNum.toString()</code></pre>

* key 객체의 telNum 키를 문자로 변환 


## includes()

<pre><code>return key.name.toString().includes(value)</code></pre>

* key 객체의 name 키에서 value 값을 포함하면 true 아니면 false 반환


## find 메소드

<pre><code>const arrA = [5, 12, 4, 6, 3, 33];

const found = arrA.find(element => element > 10);

console.log(found); // 12</code></pre>

* find 메소드는 주어진 판별 함수를 만족하는 첫번째 요소의 값을 반환, 그런 요소가 없다면 undefined를 반환.

## sort 메소드

<pre><code>result.sort(function(a,b) {
  return a.rank > b.rank ? -1 : a.rank > b.rank ? 1 : 0; // 객체의 rank 열을 내림차순으로 정렬
})</code></pre>

<pre><code>result.sort(function(a,b) {
  return a.rank < b.rank ? -1 : a.rank > b.rank ? 1 : 0; // 객체의 rank 열을 오름차순으로 정렬
})</code></pre>

* sort()메소드는 배열이나 객체를 내림 / 오름차순으로 정렬할 수 있음.

</details>

<details>
<summary>Javascript 연산자</summary>


## 비교 연산자 '==' '===' 의 차이

* ==는 유형이 달라도 값이 똑같다면 'true'를 반환해준다.
* ===는 값이 같아도 유형이 다르다면 'false'를 반환해준다.

## 논리연산자 && / || / !

* &&(AND)연산자 : 모든 항이 'true' 이어야 'true'를 반환, 하나라도 'false'면 'false'반환

* ||(OR)연산자 : 하나의 항이라도 'true'면 'true'를 반환, 모두 'false'면 'false'를 반환

* !(NOT)연산자 : 반환값이 'true'라면 'false'를 반환, 반대로 반환값이 'false'면 'true'를 반환

## typeof()

<pre><code>typeof(checkArr[0])</code></pre>

* 변수가 문자열인지 숫자인지 판별해주는 연산자
* checkArr 배열의 0번째 있는 요소의 타입을 확인, 문자열이면 string, 숫자면 number 반환

</details>

<details>
<summary>알아두면 좋은 것들</summary>

## 스크롤을 자동으로 가장 하단에 내리는 방법

<pre><code>document.body.scrollTop = document.body.scrollHeight;</code></pre>

 * 스크롤이 맨 하단으로 이동된다.

## innerHTML / textContent

|프로퍼티|textContent|innerText|innerHTML|
|----|----|----|----|
|값|raw text|rendered text|HTML parsed text
|성능|좋음|보통|나쁨
|보안|-|-|취약

* textContent는 해당 요소 내부의 원시 텍스트이다. 다른 프로퍼티에 비해 파싱이 빠름.

* innerText는 원시 텍스트가 최종적으로 렌더링 된 모습이 됨.

* innerHTML은 상대적으로 파싱이 느림. XSS공격에 취약한 사례로 언급되므로 가급적 사용 X


## getElementById / querySelector

 <pre><code>var i = document.getElementById("id");
var i = document.querySelector("#id .class");</code></pre>

 * getElementById : 처리속도는 빠름. 단, 선택자를 id밖에 사용할 수 없음 (범용성 X)
 
 * querySelector : 처리속도는 비교적 느리지만 선택자를 다양하게 사용할 수 있음

 * 처리 속도의 차이는 약 1.2배정도 차이 (결국 둘 다 빨라서 체감 x)

## Javascript에서 모든 자손 태그 삭제

<pre><code>while (parents.hasChildNodes())
        {
            parents.removeChild(parents.firstChild);
        }</code></pre>

* 부모 태그(parents)가 가진 자손 태그를 전부 삭제함

## 키보드의 키 입력을 방지하는 방법 (event.keyCode)

<pre><code>function search(event) {
        var x = event.keyCode;
        if( (x > 8 && x < 48) || ( x > 90 && x < 146) ) {
            return;
        }</code></pre>

* 키 마다 정해진 코드를 통해 조건에 맞는 키값이 입력될 경우 함수를 재시작한다.

## undefined / null ?

* undefined : 변수는 존재하지만 값이 할당되지 않았고 자료형도 정해지지 않은 상태

* null : 변수가 존재하고 자료형도 정해져 있지만 값이 null로 할당된 상태

## 객체와 변수의 비교 차이점

<pre><code>var a = {name : 1};
var b = {name : 1};
console.log(a == b) // false</code></pre>

<pre><code>var c = 1;
var d = 1;
console.log(c == d) // true</code></pre>

* 객체는 값이 같아도 할당된 메모리의 위치로 true / false 판정

* 변수는 값의 차이로 true / false 판정

## 기본적인 버블정렬 코드

<pre><code>var temp;
    for(var i = 0; i < arr.length-1; i++) {
      for(j = 0; j < arr.length - 1 - i; j++) {
        if(arr[j] < arr[j + 1]) {
          temp = arr[j];
          arr[j] = arr[j+1];
          arr[j+1] = temp;
      } 
    }
  }</pre></code>

* 앞의 데이터가 뒤의 데이터보다 작으면 앞의 데이터를 뒤의 데이터 다음에 배치한다. (내림차순)

* 오름차순으로 정렬하기 위해서는 if 구문의 부등호를 '>'으로 바꿔준다.

## target을 지정하여 클릭 이벤트리스너 구현

<pre><code>document.querySelector('#parentsNode').addEventListener('click', function(e) {
  if(e.target && e.target.nodeName == 'DIV') {
    var click_Title = e.target.id;</pre></code>

* 매개변수 e로 target을 사용하면 부모의 자식노드 각각의 이벤트를 지정할 수 있게된다.

</details>

</details>






