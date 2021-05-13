
Loop
=======================
Document
---
### **for**
* for (Initial value; conditional; increase or decrease) { sentence; }
<pre>
<code>let result="&#60p&#62";
for(let i=1;i<=10;i++){
  result += i + " ";
}
document.write(result+"&#60/p&#62");</code></pre>

### **while**
* while(conditional) { sentence; Increse or decrese; }
<pre>
<code>let j=1;
let result="&#60p&#62";
while(j<=10){
   result += j+ " ";
   j++;
}
document.write(result+"&#60/p&#62");</code></pre>

### **Object loop**
* for in <br>
  ex1) one object
<pre><code>let person ={name:'Tom',kor:99,eng:98,mat:99};        
for(let prop of person){
    document.write("&#60p&#62"+person[prop]+"&#60/p&#62");
  }
}</code></pre>

  ex2) multiple objects
<pre><code>&#60!-- 객체의 위치값 출력 (몇번째 객체인지) --&#62
let persons = [{name:'Tom', age:35},{name:'Jane', age:29},{name:'Alice', age:41}];         
for(let idx in persons){
   document.write("&#60p&#62"+idx+"&#60/p&#62"); //위치값 출력
}</code></pre>

<pre><code>&#60!-- 각 객체의 요소 출력 --&#62
let persons = [{name:'Tom', age:35},{name:'Jane', age:29},{name:'Alice', age:41}];         
for(let idx in persons){
   document.write("&#60p&#62"+persons[idx]+"&#60/p&#62"); // 배열 요소 출력
   }
}
</code></pre>
<pre><code>
let persons = [{name:'Tom', age:35},{name:'Jane', age:29},{name:'Alice', age:41}];         
for(let idx in persons){
   &#60!-- idx번째 객체의 요소들을 출력 --&#62
   let person= persons[idx]
   for(let p in person){
        document.write("&#60p&#62"+person[p]+"&#60/p&#62");
   }
}
</code></pre>
* for of
  * Similar to Iterator, hasNext, and next methods in Java.
<pre><code>let persons = [{name:'Tom', age:35},{name:'Jane', age:29},{name:'Alice', age:41}];         
for(let person of persons){
  for(let p in person){
    document.write("&#60p&#62"+person[p]+"&#60/p&#62");
  }
}</code></pre>

---------------------------
Code
----
html : [30loop.html](https://github.com/hi-choi/web3set/blob/master/30loop.html) <br>

Note
----

[Previous Document](https://github.com/hi-choi/web3set/wiki)