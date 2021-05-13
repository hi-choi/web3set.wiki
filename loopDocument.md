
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
![for](https://github.com/hi-choi/web3set/blob/master/wikiImg/img1_30loop.PNG)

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
![while](https://github.com/hi-choi/web3set/blob/master/wikiImg/img1_30loop.PNG)


### **Object loop**
* for in <br>
  ex1) one object
<pre><code>let person ={name:'Tom',kor:99,eng:98,mat:99};        
for(let prop of person){
    document.write("&#60p&#62"+person[prop]+"&#60/p&#62");
  }
}</code></pre>
![object](https://github.com/hi-choi/web3set/blob/master/wikiImg/img2_30loop.PNG)

  ex2) multiple objects
<pre><code>&#60!-- Print the position value of the object (In other words, the object number) --&#62
let persons = [{name:'Tom', age:35},{name:'Jane', age:29},{name:'Alice', age:41}];         
for(let idx in persons){
   document.write("&#60p&#62"+idx+"&#60/p&#62");
}</code></pre>
![object](https://github.com/hi-choi/web3set/blob/master/wikiImg/img3_30loop.PNG)

<pre><code>&#60!-- Print each object's element --&#62
let persons = [{name:'Tom', age:35},{name:'Jane', age:29},{name:'Alice', age:41}];         
for(let idx in persons){
   document.write("&#60p&#62"+persons[idx]+"&#60/p&#62");
   }
}
</code></pre>
![object](https://github.com/hi-choi/web3set/blob/master/wikiImg/img4_30loop.PNG)

<pre><code>
let persons = [{name:'Tom', age:35},{name:'Jane', age:29},{name:'Alice', age:41}];         
for(let idx in persons){
   &#60!-- Display the elements of the idxth object --&#62
   let person= persons[idx]
   for(let p in person){
        document.write("&#60p&#62"+person[p]+"&#60/p&#62");
   }
}
</code></pre>
![object](https://github.com/hi-choi/web3set/blob/master/wikiImg/img5_30loop.PNG)

* for of
  * Similar to Iterator, hasNext, and next methods in Java.
<pre><code>let persons = [{name:'Tom', age:35},{name:'Jane', age:29},{name:'Alice', age:41}];         
for(let person of persons){
  for(let p in person){
    document.write("&#60p&#62"+person[p]+"&#60/p&#62");
  }
}</code></pre>
![object](https://github.com/hi-choi/web3set/blob/master/wikiImg/img6_30loop.PNG)

---------------------------
Code
----
html : [30loop.html](https://github.com/hi-choi/web3set/blob/master/30loop.html) <br>

Note
----

[Previous Document](https://github.com/hi-choi/web3set/wiki)