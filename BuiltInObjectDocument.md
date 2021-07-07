
내장객체
=======================
Document
---
### **내장객체란**
* 브라우저에 미리 정의되어 사용자가 바로 사용할 수 있도록 만들어진 객체

### **Math**
* min, max : 최소값, 최대값
<pre><code>document.write(Math.min(1,10,-10,0) + '&#60br&#62');
document.write(Math.max(1,10,-10,0) + '&#60br&#62');</code></pre>

* round : 반올림
<pre><code>document.write(Math.round(123.456) + '&#60br&#62');
document.write(Math.round(567.890) + '&#60br&#62');</code></pre>

* ceil, floor : 올림, 내림
<pre><code>document.write(Math.ceil(123.456) + '&#60br&#62');
document.write(Math.floor(567.890) + '&#60br&#62');</code></pre>

* random : 난수 생성
  * (Math.random * (최대값 - 최소값) + 최소값) + 1
<pre><code>// 1~45사이 임의의 난수 6개 생성
let min = 0, max =44;
for(let i=0;i<6;i++){
    let random = Math.floor((Math.random()*(max-min) + min)+1 );
    document.write(random +'&#60br&#62');
}</code></pre>

### **String**
* fromCharCode : ASCII코드가 나타내는 문자 출력
<pre><code>document.write(String.fromCharCode(65)+"&#60br&#62");
document.write(String.fromCharCode(97)+"&#60br&#62");
document.write(String.fromCharCode(48)+"&#60br&#62");</code></pre>

* charCodeAt : 문자의 ASCII코드 출력
<pre><code>document.write('Aa0'.charCodeAt(0)+"&#60br&#62");
document.write('Aa0'.charCodeAt(1)+"&#60br&#62");
document.write('Aa0'.charCodeAt(2)+"&#60br&#62");</code></pre>

* indexOf : 문자 위치 찾기(좌 -> 우)
  * 문자가 존재하면 해당 문자의 위치값 출력
  * 문자가 존재하지 않으면 -1 출력
  * 문자가 여러개 존재할 경우
    * 탐색 위치를 지정하지 않을 경우 처음 발견한 값을 출력
    * 탐색 위치를 지정할 경우 그 위치에서부터 처음 발견한 값을 출력
<pre><code>let str = 'abc123XYZabc';

document.write(str.indexOf('XYZ')+"&#60br&#62");
document.write(str.indexOf('abcd')+"&#60br&#62");
//문자가 여러 개 존재할 경우
document.write(str.indexOf('abc')+"&#60br&#62");
document.write(str.indexOf('abc',5)+"&#60br&#62");</code></pre>

* lastIndexOf : 문자 위치 찾기(우 -> 좌)
<pre><code>let str = 'abc123XYZabc';
document.write(str.lastIndexOf('abc')+"&#60br&#62");</code></pre>

* charAt : 특정 위치 문자 추출
<pre><code>let jumin = '123456-1234567';
document.write(jumin.charAt(7)+"&#60br&#62");</code></pre>

* slice(n,m) : n ~ m-1 범위 내 문자/문자열 추출
<pre><code>let jumin = '123456-1234567';
document.write(jumin.slice(0,6)+"&#60br&#62"); // 123456

document.write(jumin.slice(7,14)+"&#60br&#62"); // 1234567
document.write(jumin.slice(7,)+"&#60br&#62"); // 1234567

document.write(jumin.slice(-7,-1)+"&#60br&#62"); // 1234567
document.write(jumin.slice(-7,)+"&#60br&#62"); // 1234567

document.write(jumin.slice(7,8)+"&#60br&#62"); // 12</code></pre>

* substring(n,m) : n ~ m-1 범위 내 문자/문자열 추출
<pre><code>let jumin = '123456-1234567';
document.write(jumin.substring(7,8)+"&#60br&#62");</code></pre>

* substr : 지정한 위치에서 지정한 갯수만큼 문자열 추출
<pre><code>let jumin = '123456-1234567';
document.write(jumin.substr(7,1)+"&#60br&#62");</code></pre>

* split : 지정한 구분자를 기준으로 문자들을 분리
<pre><code>str = 'abc|123|xyz';
document.write(str.split('|')+"&#60br&#62");</code></pre>

### **정규표현식**
* ^(캐럿) : 문자열의 시작을 의미 (^a)
* $(달러) : 문자열의 끝을 의미(z$)
* . : 임의의 한 문자
* + : 1 이상 반복 (.+)
* ? : 0 또는 1 반복 (.?)
* * : 0 이상 반복 (.*)
// {m,n} : 최소 m, 최대 n 반복 (.{m,n})

            // | : or를 의미(x|y)
            // [] : 선택가능한 문자들의 모음 ([abc])
            // [^] : 선택문자에서 제외 [^xyz]
            // [-] : 문자열 범위 (a-zA-Z0-9)

            // 특정문자열이 index.html로 시작하는지 또는 html로 끝나는지 검사
            // 정규표현식을 이용해서 문자열을 검사하려면 test함수 사용
            // 조건에 맞는 문자열을 찾으면 true 반환, 그렇지 않으면 false 반환
---------------------------
Code
----
html : [33globalObject.html](https://github.com/hi-choi/web3set/blob/master/33globalObject.html) <br>

Note
----

[Previous Document](https://github.com/hi-choi/web3set/wiki)