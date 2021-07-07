
jquery
=======================
Document
---
### **사용방법**
* https://code.jquery.com/jquery/ 링크에 접속해 사용할 jquery버전 선택후 script태그 내에 삽입
<pre><code>&#60script src="https://code.jquery.com/jquery-3.5.1.min.js"&#62&#60/script&#62</code></pre>
* 기본 문법
<pre><code>$(선택자).동작함수()</code></pre>

* 실행블럭
<pre><code>$(document.ready(function(){}));
$(function() {});</code></pre>

### **사용예제**
* 이벤트 적용
<pre><code>&#60button type="button" id="hellobtn"&#62여기를 클릭하세요&#60/button&#62
&#60button type="button" id="hidebtn"&#62숨기기&#60/button&#62
&#60button type="button" id="showbtn"&#62보이기&#60/button&#62</code></pre>
<pre><code>&#60script&#62
$('#hellobtn').click(function(){
     alert('Hello, World!!');
});
$('#hidebtn').click(function(){
     $('#eventxt').hide();
});
$('#showbtn').click(function(){
     $('#eventxt').show();
});
&#60/script&#62</code></pre>
* css 효과 적용
<pre><code>&#60button type="button" id="colorbtn"&#62색상바꾸기&#60/button&#62</code></pre>
<pre><code>&#60script&#62
$('#colorbtn').click(function(){
  $('#txt').css('color','red');
});
&#60/script&#62</code></pre>

* ajax 적용
<pre><code>&#60button type="button" id="ajaxbtn"&#62ajax 테스트&#60/button&#62
&#60button type="button" id="ajaxbtn2"&#62ajax 테스트2&#60/button&#62
&#60p id="result"&#62&#60/p&#62</code></pre>
<pre><code>&#60script&#62
 // get방식의 ajax : $.get(URL, {데이터}, 콜백함수);
$('#ajaxbtn').click(function(){
    $.get('http://127.0.0.1:65069/hello.txt',{},
         function(data, status){
              console.log(status);
              $('#result').html(data);
    });
});

$('#ajaxbtn2').click(function(){execajax();});
   function execajax(){
     $.ajax({
          url:'http://127.0.0.1:65069/hello.txt',
          data: {},
          method: 'GET',
          dataType: 'text'
     })

    .done(function(data){
          $('#result').html(data).css('color','red');
    })// ajax 요청 성공시

    .fail(function(xhr, status, errorThrown){
          alert(status + '/' + errorThrown);
     })// ajax 요청 실패시

    .always(function(xhr, status){
          alert('ajax 실행 완료!');
     }); // ajax 처리종료시
}
&#60/script&#62</code></pre>

---------------------------
Code
----
html : [38jquery.html](https://github.com/hi-choi/web3set/blob/master/38jquery.html) <br>

Note
----

[Previous Document](https://github.com/hi-choi/web3set/wiki)