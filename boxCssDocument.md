
Box
=======================
Document
---
Box Model
* All html elements can be expressed in a box shape, and boxes can be divided into outer margins, borders, and inner margins.
* Box model can be resized with width and height properties
* However, inline elements cannot be changed width/height.
<pre><code>&#60p class="box"&#62Hello, World!!&#60/p&#62
&#60span class="box"&#62Hello, World!!&#60/span&#62</code></pre>
<pre><code>.box {width: 300px; height:150px;
   background:yellow; margin : 10px 0px;}</code></pre>
![box](https://github.com/hi-choi/web3set/blob/master/wikiImg/img1_14box.PNG)

### **padding**
* 4 attribute : up, right, down, left (clockwise)
* 3 attribute : up, left/right, down
* 2 attribute : up/down, left/right
<pre><code>&#60p>&#60div class="box box2"&#62Box1&#60/div&#62
&#60div class="box box3"&#62Box1&#60/div&#62
&#60div class="box box4"&#62Box1&#60/div&#62</code></pre>
<pre><code>.box2 {padding : 10px 20px 30px 40px}
.box3 {padding : 40px 20px}
.box4 {padding : 20px 30px 20px}</code></pre>
![box](https://github.com/hi-choi/web3set/blob/master/wikiImg/img2_14box.PNG)

### **margin**
* 4 attribute : up, right, down, left (clockwise)
* 3 attribute : up, left/right, down
* 2 attribute : up/down, left/right
<pre><code>&#60p>&#60div class="box box5"&#62Box4&#60/div&#62
&#60div class="box box6"&#62Box5&#60/div&#62
&#60div class="box box7"&#62Box6&#60/div&#62</code></pre>
<pre><code>.box5 {padding : 10px 20px 30px 40px}
.box6 {padding : 40px 20px}
.box7 {padding : 20px 30px 20px}</code></pre>
![box](https://github.com/hi-choi/web3set/blob/master/wikiImg/img3_14box.PNG)

---------------------------
Code
----
html : [14box.html](https://github.com/hi-choi/web3set/blob/master/14box.html) <br>

Note
----

[Previous Document](https://github.com/hi-choi/web3set/wiki)