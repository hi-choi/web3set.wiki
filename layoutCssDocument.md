
layout
=======================
position : static | absolute | relative | fixed
---
### **static**
* default value
* It is a method of arranging elements in order from top to bottom and left to right according to the flow of the web page.
<pre><code>&#60div class="box bg1"&#62&#60/div&#62
&#60div class="box bg2"&#62&#60/div&#62
&#60div class="box bg3"&#62&#60/div&#62</code></pre>
<pre><code>.box {width:200px;height:70px;}
.bg1 {background:skyblue;}
.bg2 {background:aliceblue;}
.bg3 {background:blue;}</code></pre>
![layout](https://github.com/hi-choi/web3set/blob/master/wikiImg/img1_18layout.PNG)

### **absolute**
* The element is placed at a location that is separated by a specified value up, down, left, and right from the upper element.
* If there is no parent element, the body tag is regarded as the parent element.
<pre><code>&#60div class="box bg4 ab1"&#62&#60/div&#62
&#60div class="box bg5 ab2"&#62&#60/div&#62
&#60div class="box bg6 ab3"&#62&#60/div&#62</code></pre>
<pre><code>.box {width:200px;height:70px;}
.ab1, .ab2, .ab3 { position: absolute;}
.ab1 { top: 50px; left: 50px;}
.ab2 { top: 70px; left: 70px;}
.ab3 { top: 100px; left: 100px;}
.bg4 {background:crimson;}
.bg5 {background:salmon;}
.bg6 {background:red; }</code></pre>
![layout](https://github.com/hi-choi/web3set/blob/master/wikiImg/img2_18layout.PNG)

### **relative**
* Place the element at a location that is separated by a specified value up, down, left, and right from the current position.
<pre><code>&#60div class="box bg7 rt1"&#62&#60/div&#62
&#60div class="box bg8 rt2"&#62&#60/div&#62
&#60div class="box bg9 rt3"&#62&#60/div&#62</code></pre>
<pre><code>.box {width:200px;height:70px;}
.rt1, .rt2, .rt3 {position:relative;}
.bg7{background:lightseagreen;}
.bg8{background:lightgreen;}
.bg9{background:green;}</code></pre>
![layout](https://github.com/hi-choi/web3set/blob/master/wikiImg/img3_18layout.PNG)

### **fixed**
* Placing the component on the basis of the visible area of the viewport apparatus that web page is shown
* That is, all elements are positioned relative to the top left corner of the visible area.
* The position does not change even if you scroll down
<pre><code>&#60div class="box bg10 fx1"&#62&#60/div&#62
&#60div class="box bg11 fx2"&#62&#60/div&#62
&#60div class="box bg12 fx3"&#62&#60/div&#62</code></pre>
<pre><code>.box {width:200px;height:70px;}
.fx1, .fx2, .fx3 {position:fixed;}
.fx1 { top: 50px; right: 50px;}
.fx2 { top: 70px; right: 70px;}
.fx3 { top: 100px; right: 100px;}
.bg10{background:purple;}
.bg11{background:mediumpurple;}
.bg12{background:indigo;}</code></pre>
![layout](https://github.com/hi-choi/web3set/blob/master/wikiImg/img4_18layout.PNG)
---------------------------
Code
----
html : [19float.html](https://github.com/hi-choi/web3set/blob/master/19float.html) <br>

Note
----

[Previous Document](https://github.com/hi-choi/web3set/wiki)