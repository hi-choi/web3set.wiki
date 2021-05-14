
float
=======================
Document
---
### **float**
* float : left | right
  * After placement is complete, the float attribute should be cleared via **clear**.
<pre><code>&#60!-- float:left --&#62
&#60div class="box bg1"&#62&#60/div&#62
&#60div class="box bg2"&#62&#60/div&#62
&#60div class="box bg3"&#62&#60/div&#62
&#60p style="clear:both; padding-top:10px;"&#62&#60/p&#62</code></pre>
<pre><code>/* float:left*/
.box {width:200px;height:70px;float:left;}
.bg1 {background:skyblue;}
.bg2 {background:aliceblue;}
.bg3 {background:blue;}</code></pre>

<pre><code>&#60!-- float:right --&#62
&#60div class="bg1 fl2"&#62&#60/div&#62
&#60div class="bg2 fl2"&#62&#60/div&#62
&#60div class="bg3 fl2"&#62&#60/div&#62
&#60p style="clear:both; padding-top:10px;"&#62&#60/p&#62</code></pre>
<pre><code>/* float:right*/
.bg1 {background:skyblue;}
.bg2 {background:aliceblue;}
.bg3 {background:blue; }
.fl2 {width:200px;height:70px; float:right}</code></pre>
![float](https://github.com/hi-choi/web3set/blob/master/wikiImg/img1_19float.PNG)

### **overflow**
* overflow : auto | hidden
  * auto : Use scroll bars to express overflowing content
  * hidden : cut out overflowing content
* text-overflow : ellipsis
* whietspace : normal | nowrap
  * nowrap : Turn off line break
<pre><code>&#60!-- overflow : auto --&#62
&#60div class="box2 of1"&#62
Morbi facilisis, metus vel faucibus maximus, metus diam porttitor felis, ac mollis sem risus sed felis. Donec mollis eleifend augue eu aliquam. Donec pretium erat ut ipsum gravida, ac viverra dolor pharetra. Ut finibus congue congue. Integer dui nibh, tristique in mattis sed, tempor eu ligula. Aenean viverra euismod dictum. Etiam ultrices urna ut orci feugiat maximus. Aenean quis arcu tortor. Mauris finibus bibendum fringilla. Nunc vitae ex venenatis, laoreet risus sed, tempor sem.
&#60/div&#62</code></pre>
<pre><code>.box2 {width:200px; height:100px;
  border: 1px solid blue; }
.of1 {overflow:auto;}</code></pre>
![float](https://github.com/hi-choi/web3set/blob/master/wikiImg/img2_19float.PNG)

<pre><code>&#60!-- overflow : hidden --&#62
&#60div class="box2 of2"&#62
Morbi facilisis, metus vel faucibus maximus, metus diam porttitor felis, ac mollis sem risus sed felis. Donec mollis eleifend augue eu aliquam. Donec pretium erat ut ipsum gravida, ac viverra dolor pharetra. Ut finibus congue congue. Integer dui nibh, tristique in mattis sed, tempor eu ligula. Aenean viverra euismod dictum. Etiam ultrices urna ut orci feugiat maximus. Aenean quis arcu tortor. Mauris finibus bibendum fringilla. Nunc vitae ex venenatis, laoreet risus sed, tempor sem.
&#60/div&#62</code></pre>
<pre><code>.box2 {width:200px; height:100px;
  border: 1px solid blue; }
.of2 {overflow:hidden;}</code></pre>
![float](https://github.com/hi-choi/web3set/blob/master/wikiImg/img3_19float.PNG)

<pre><code>&#60!-- overflow : hidden; text-overflow : ellipse; white-space:nowrap --&#62
&#60div class="box3 of3"&#62
Morbi facilisis, metus vel faucibus maximus, metus diam porttitor felis, ac mollis sem risus sed felis. Donec mollis eleifend augue eu aliquam. Donec pretium erat ut ipsum gravida, ac viverra dolor pharetra. Ut finibus congue congue. Integer dui nibh, tristique in mattis sed, tempor eu ligula. Aenean viverra euismod dictum. Etiam ultrices urna ut orci feugiat maximus. Aenean quis arcu tortor. Mauris finibus bibendum fringilla. Nunc vitae ex venenatis, laoreet risus sed, tempor sem.
&#60/div&#62</code></pre>
<pre><code>.box2 {width:200px; height:100px;
  border: 1px solid blue; }
.of3 {white-space: nowrap; overflow: hidden;
      text-overflow: ellipsis;}</code></pre>
![float](https://github.com/hi-choi/web3set/blob/master/wikiImg/img4_19float.PNG)

---------------------------
Code
----
html : [19float.html](https://github.com/hi-choi/web3set/blob/master/19float.html) <br>

Note
----
The contents of the Paragraph Tag use the contents of the lorem ipsum of the lipsum.com site.

[Previous Document](https://github.com/hi-choi/web3set/wiki)