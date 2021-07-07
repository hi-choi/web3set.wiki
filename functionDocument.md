
Function
=======================
Document
---
### **사용방법**
* 하나의 특별한 목적을 수행하기 위해 설계되고 작성된 코드들의 묶음
* js에서는 함수를 일종의 자료형으로 인식
* function이라는 예약어 사용
<pre><code>function 이름 (매개변수들...) {
     함수몸체
}</code></pre>

* 예제 - 구구단
<pre><code>&#60script&#62
// 함수 정의
function gugudan(){
      for (let i=1; i<=9; ++i){
         document.write('7 x ' +  i + ' = ' + (7*i) + '&#60br&#62');
      }
}

// 함수 호출
gugudan();
&#60/script&#62</code></pre>

### **매개변수와 리턴값**
* return
  * 함수를 호출한 주체에게 결과값을 넘김
<pre><code>//함수 정의
function gugudan3(){
      document.write('&#60hr&#62');
      let dan=prompt('단을 입력하세요(1~9)');
      let result='';  //출력결과를 저장할 변수 선언

      for (let i=1; i<=9; ++i){
          result += dan +' x ' +  i + ' = ' + (dan*i) + '&#60br&#62';
      }

      return result;  //모아둔 결과를 호출자에게 넘김
}

// 함수 호출
document.write(gugudan3());</code></pre>

* 매개변수
<pre><code>// 함수 정의
function compute(x,y) {
      let sum = x+y;
      let sub = x-y;
      let mul = x*y;
      let div = x/y;

      let result = sum + '/' + sub + '/' + mul + '/' + div + '&#60br&#62';
      document.write(result);
      return result;
}
// 함수 호출
compute(10,5);
</code></pre>

### **익명함수(anonymous function)**
* 이름을 지정하지 않고 정의한 함수
* 함수정의와 동시에 함수실행 가능
* 기본 형태
<pre><code>let sayHello2 = function (msg){
    document.write(msg+''+'<br>');
}
sayHello2('Hello, World, again!!');</code></pre>
* 람다lambda식 사용
<pre><code>let sayHello3 = msg => document.write(msg+'<br>');
sayHello3('Hello, World, repeat!!');</code></pre>

* 함수 정의와 동시에 실행
<pre><code>(function (msg) {
   document.write(msg+'<br>');
})('Hello, World, iterate!!');</code></pre>

### **함수제어**
* setTimeout
  * 일정시간이 지난후 한번만 실행
  * `setTimeout(함수명, 시간(ms))`
* setInterval
  *  일정시간을 간격으로 반복 실행
  * `setInterval(함수명, 시간(ms))`
* 1000 = 1초
<pre><code>function today(){
   let today = new Date();
   let result = today.getFullYear() + '년 '
                + (today.getMonth()+1)+'월 '
                + today.getDate()+'일<br>';

   result += today.getHours() + '시 '
                +(today.getMinutes())+'분 ' +
                today.getSeconds() + '초<br>';

   let t = document.getElementById('today');
   t.innerHTML = result;
}

//setTimeout(today,5000); //5초가 지난후 today 1번 실행
setInterval(today,1000); // 1초 간격으로 today 실행</code></pre>

---------------------------
Code
----
html : [32function.html](https://github.com/hi-choi/web3set/blob/master/32function.html) <br>

Note
----

[Previous Document](https://github.com/hi-choi/web3set/wiki)