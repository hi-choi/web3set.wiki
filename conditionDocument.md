
Data Type
=======================
Condition
---
### **if**
* if() {}
* if() {} else {}
* if() {} else if {} else {}
<pre>
<code>let kor = 99;
let eng = 98;
let mat = 99;
let grd = 'F';
tot = kor + eng + mat;
avg = tot / 3;

if (avg >= 90) grd = 'A+';
else if (avg>=80) grd='B+';
else if (avg>=70) grd='C+';
else if (avg>=60) grd='D+';
else grd='F'; </code></pre>

### **switch**
* switch(conditional) { <br>
     case value1 : sentence1; break; <br>
     case value2 : sentence2; break; <br>
     case value3 : sentence3; break; <br>
  }
<pre><code>let kor = 99;
let eng = 98;
let mat = 99;
let grd = 'F';
tot = kor + eng + mat;
avg = tot / 3;

let x = Math.floor(avg/10);
switch(x){
  case 10 :
  case 9 : grd = 'A+'; break;
  case 8 : grd = 'B+'; break;
  case 7 : grd = 'C+'; break;
  case 6 : grd = 'D+'; break;
  default: grd='F';
}
</code></pre>
---------------------------
Code
----
html : [29condition.html](https://github.com/hi-choi/web3set/blob/master/29condition.html) <br>

Note
----

[Previous Document](https://github.com/hi-choi/web3set/wiki)