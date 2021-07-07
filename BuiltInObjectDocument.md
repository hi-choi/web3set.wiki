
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
* test함수 사용
* 정규 표현식 문자
<pre><code>// ^(캐럿) : 문자열의 시작을 의미 (^a)
// $(달러) : 문자열의 끝을 의미(z$)

// . : 임의의 한 문자를 의미
// + : 1 이상 반복 (.+)
// ? : 0 또는 1 반복 (.?)
// * : 0 이상 반복 (.*)
// {m,n} : 최소 m, 최대 n 반복 (.{m,n})

// | : or를 의미(x|y)
// [] : 선택가능한 문자들의 모음 ([abc])
// [^] : 선택문자에서 제외 [^xyz]
// [-] : 문자열 범위 (a-zA-Z0-9)</code></pre>

* 예제1 : 특정 값으로 시작하거나 끝나는지 확인하기
<pre><code>let fname = 'index.html';
// index로 시작하는지 확인하기
let reg1 = /^index/;
document.write(reg1.test(fname)+"&#60br&#62");

// html로 끝나는지 확인하기
let reg2 = /html$/;
document.write(reg2.test(fname)+"&#60br&#62");</code></pre>

* 예제2 : 전화번호 규칙 설정 
<pre><code>reg1 = /[0-9]{2,3}-[0-9]{4}-[0-9]{4}/;

let data1 = '02-1234-1234';
let data2 = '032-1234-1234';
let data3 = '010-1234-1234';
document.write(reg1.test(data1)+"&#60br&#62");
document.write(reg1.test(data2)+"&#60br&#62");
document.write(reg1.test(data3)+"&#60br&#62");</code></pre>

* 예제3 : 주민번호 규칙 설정
  * 앞자리 : 년[0-9]{2}, 월(0[1-9]|1[0-2]), 일(0[1-9]|12[0-9]|3[01])
  * 뒷자리 : 첫번째 자리[1-4], 두번째 이후 자리[0-9]{6}
<pre><code>reg2 = /[0-9]{2}(0[1-9]|1[0-2])(0[1-9]|[12][0-9]|3[01])-[1-4][0-9]{6}/;
let data4 = '123456-1234567';
let data5 = '941010-1234567';;
document.write(reg2.test(data4)+"&#60br&#62");
document.write(reg2.test(data5)+"&#60br&#62");</code></pre>

* 예제4 : 아이디 규칙 설정
  * 조건 1 : 알파벳 소문자로 시작
  * 조건 2 : 대문자, 소문자, 숫자 사용가능
  * 조건 3 : 총 문자 길이 7~15
<pre><code>let reg3 = /^[a-z][A-Za-z0-9]{6,14}$/;
let data6 = 'a1x2y3zbc';
let data7 = 'abcX98';
let data8 = '9cba123x';

document.write(reg3.test(data6)+"&#60br&#62");
document.write(reg3.test(data7)+"&#60br&#62");
document.write(reg3.test(data8)+"&#60br&#62");</code></pre>

* 예제5 : 비밀번호 규칙 설정
  * 조건 1 : 알파벳 소문자로 시작
  * 조건 2 : 대문자, 소문자, 숫자, 특수문자(!@#$-)를 최소 하나 이상 포함할 것
  * 조건 3 : 총 문자 길이 8~16
<pre><code>let reg4 = /^[a-z](?=.+[A-Z])(?=.+[0-9])(?=.*[!@#$-])[A-Za-z0-9!@#$-]{7,15}/;
reg4=/^[a-z][A-Za-z0-9!@#S-]{7,15}$/
let data9  = '123xyz!Abc';
let data10  = 'abc0123Xyz!';
let data11  = 'a!aZ1231';

document.write(reg4.test(data9)+"&#60br&#62");
document.write(reg4.test(data10)+"&#60br&#62");
document.write(reg4.test(data11)+"&#60br&#62");</code></pre>
---------------------------
Code
----
html : [33globalObject.html](https://github.com/hi-choi/web3set/blob/master/33globalObject.html) <br>

Note
----

[Previous Document](https://github.com/hi-choi/web3set/wiki)