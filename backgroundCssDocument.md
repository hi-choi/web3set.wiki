
Background
=======================
Document
---
### **Background Color**
* background-color
<pre><code>&#60p style="background-color:gold;"&#62Can you this sentence?&#60/p&#62</code></pre>
![background](https://github.com/hi-choi/web3set/blob/master/wikiImg/img1_16background.PNG)

### **Background Image**
* background-image : url(path);
* background-repeat : no-repeat | repeat-x | repeat-y
* background-position : center | left | right
<pre><code>&#60div class="box box1"&#62&#60/div&#62</code></pre>
<pre><code>.box {width:300px;height:200px;}
.box1 {background-image: url(img/castle.png);}</code></pre>
![background](https://github.com/hi-choi/web3set/blob/master/wikiImg/img2_16background.PNG)

<pre><code>&#60div class="box box2"&#62&#60/div&#62</code></pre>
<pre><code>.box {width:300px;height:200px;}
.box2 {background-image: url(img/castle.png);
       background-repeat:repeat-x;}</code></pre>
![background](https://github.com/hi-choi/web3set/blob/master/wikiImg/img3_16background.PNG)

<pre><code>&#60div class="box box3"&#62&#60/div&#62</code></pre>
<pre><code>.box {width:300px;height:200px;}
.box3 {background-image: url(img/castle.png);
       background-repeat:no-repeat;}
</code></pre>
![background](https://github.com/hi-choi/web3set/blob/master/wikiImg/img4_16background.PNG)

<pre><code>&#60div class="box box4"&#62&#60/div&#62</code></pre>
<pre><code>.box {width:300px;height:200px;}
.box4 {background-image: url(img/castle.png);
       background-repeat:no-repeat;
       background-position: center;}
</code></pre>
![background](https://github.com/hi-choi/web3set/blob/master/wikiImg/img5_16background.PNG)

### **Image Sprite**
* It refers to the technique of managing the images used in web pages by combining them into one image file.
* Whenever an image is requested from a web page, it communicates with the server. If you have a lot of images, frequent requests will slow down image loading and cause excessive server load.
* On the other hand, if you use sprites, you can reduce server requests to just a few times, and there is an effect of shortening the loading time. Also, it is simpler to manage only a few files than to manage many image files.
<pre><code>&#60div class="sprite1"&#62&#60/div&#62
&#60div class="sprite2"&#62&#60/div&#62
&#60div class="sprite3"&#62&#60/div&#62
</code></pre>
<pre><code>.sprite1 {width:96px; height:45px;}
.sprite2 {width:48px; height:45px;}
.sprite3 {width:48px; height:45px;
          background-position: -51px 0}
</code></pre>
![background](https://github.com/hi-choi/web3set/blob/master/wikiImg/img7_16background.PNG)

### **Bullet image**
* list-style-image : url(path)
* background : url(path)
<pre><code>&#60ul&#62
  &#60li&#62one&#60/li&#62
  &#60li&#62two&#60/li&#62
  &#60li&#62one&#60/li&#62
  &#60li&#62one&#60/li&#62
  &#60li&#62one&#60/li&#62
&#60/ul&#62</code></pre>
<pre><code>ul {
   list-style-type:none;
   margin:0;
   padding:0;
}
ul li {
   background: url(img/target.png) no-repeat left top;
   height:35px;
   padding-left:35px;
}</code></pre>
![background](https://github.com/hi-choi/web3set/blob/master/wikiImg/img6_16background.PNG)
---------------------------
Code
----
html : [16backgroundV2.html](https://github.com/hi-choi/web3set/blob/master/16backgroundV2.html) <br>

Note
----

[Previous Document](https://github.com/hi-choi/web3set/wiki)