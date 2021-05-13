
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

### **border**
* border-width
* border-style : none, dotted, dashed, solid, double, groove, ridge, inset, outset
* border-color
<pre><code>&#60p>&#60div class="box box8"&#62Box7&#60/div&#62
&#60div class="box box9"&#62Box8&#60/div&#62
&#60div class="box box10"&#62Box9&#60/div&#62
&#60div class="box box11"&#62Box10&#60/div&#62</code></pre>
<pre><code>.box8 {border-style:solid; border-width:1px; border-color:navy;}
.box9 {border: 5px double red;}
.box10 {border : 3px dotted blue;}
.box11 {border : 3px solid black; border-radius:15px; text-align:center;
         height:100px; padding-top:75px;}</code></pre>
![box](https://github.com/hi-choi/web3set/blob/master/wikiImg/img4_14box.PNG)

### shadow
* box-shadow : left/right up/down cloudiness color
<pre><code>&#60p>&#60div class="box box12"&#62Box11&#60/div&#62</code></pre>
<pre><code>.box12 {box-shadow:10px 10px 5px  black;
   text-align: center; height:100px; padding-top:45px; font-size:50px;}</code></pre>
![box](https://github.com/hi-choi/web3set/blob/master/wikiImg/img5_14box.PNG)

### gradient
* linear-gradient : direction colors
<pre><code>&#60p>&#60div class="box box13"&#62Box12&#60/div&#62
&#60p>&#60div class="box box14"&#62Box13&#60/div&#62
&#60p>&#60div class="box box15"&#62Box14&#60/div&#62</code></pre>
<pre><code>.box13 {background:linear-gradient(red,yellow);}
.box14 {background:linear-gradient(to right, red,yellow);}
.box15 {background:linear-gradient(to right, red,orange,yellow,green,blue,navy,purple);
   width:500px; height:100px;}</code></pre>
![box](https://github.com/hi-choi/web3set/blob/master/wikiImg/img6_14box.PNG)

### display
* Mainly used to make a web page in a desired shape according to the user's intention when configuring the layout.
* block, inline, inline-block, table, none
<pre><code>&#60p>&#60div class="box box16"&#62Box15&#60/div&#62</code></pre>
<pre><code>.box16 {display:none;}
/*.box16 {display:inline;}*/</code></pre>

### visibility
* Depending on the event, certain elements can be hidden or displayed on the screen.
* However, unlike a display, its shape still remains even if it is not visible on the screen.
<pre><code>&#60p>&#60div class="box box17"&#62Box16&#60/div&#62</code></pre>
<pre><code>.box17 {visibility: hidden;}</code></pre>

### transparency
* opacity
<pre><code>&#60p>&#60div class="box box18"&#62Box17&#60/div&#62
&#60p>&#60div class="box box19"&#62Box18&#60/div&#62
&#60p>&#60div class="box box20"&#62Box19&#60/div&#62</code></pre>
<pre><code>.box18 {background:black; opacity:0.7; color:white;}
.box19 {background:black; opacity:0.5; color:white;}
.box20 {background:black; opacity:0.3; color:white;}</code></pre>
![box](https://github.com/hi-choi/web3set/blob/master/wikiImg/img7_14box.PNG)

---------------------------
Code
----
html : [14box.html](https://github.com/hi-choi/web3set/blob/master/14box.html) <br>

Note
----
[Previous Document](https://github.com/hi-choi/web3set/wiki)