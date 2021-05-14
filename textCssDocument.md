
Text
=======================
Document
---
### **color**
* There are three main ways to designate colors.
  * Color name : red, blue, green
  * Hexadecimal code : #red green blue (maximum value 00~FF)
  * Decimal code : rgb (red, green, blue), (maximum value 0~255)
<pre><code>&#60p style="color:red"&#62Can you see this sentence?&#60/p&#62
&#60p style="color:#0000FF"&#62Can you see this sentence?&#60/p&#62
&#60p style="color:rgb(255,0,0)"&#62Can you see this sentence?&#60/p&#62</code></pre>
![text](https://github.com/hi-choi/web3set/blob/master/wikiImg/img1_15text.PNG)

### **font**
* font-family
* One or several fonts can be set, but the fonts are read and displayed in order depending on their existence.
<pre><code>&#60p style="font-family:'궁서체'"&#62이글이 보이나요?&#60/p&#62
&#60p style="font-family:굴림체1,'맑은 고딕'"&#62이글이 보이나요?&#60/p&#62
&#60p style="font-family:'Times New Roman'"&#62Can you see this sentence?&#60/p&#62</code></pre>
![text](https://github.com/hi-choi/web3set/blob/master/wikiImg/img2_15text.PNG)

### **web font**
* Fonts that are not installed on your computer can be downloaded from the Internet and used.
* @font-face
* Please note that usage is different for each web font support site.
<pre><code>&#60p style="font-family:'궁서체'"&#62이글이 보이나요?&#60/p&#62
&#60p class="df" style="font-size:20px"&#62이글이 보이나요?&#60/p&#62
&#60p class="nf" style="font-size:20px"&#62Can you see this sentence?&#60/p&#62</code></pre>
<pre><code>&#60head&#62
  &#60link rel="preconnect" href="https://fonts.gstatic.com"&#62
  &#60link href="https://fonts.googleapis.com/css2?family=Do+Hyeon&family=Stylish&display=swap" rel="stylesheet"&#62
  &#60link rel="preconnect" href="https://fonts.gstatic.com"&#62
  &#60link href="https://fonts.googleapis.com/css2?family=Stylish&display=swap" rel="stylesheet"&#62
  &#60style&#62
      .df {font-family:'Do Hyeon', sans-serif}
      .nf {font-family:'Stylish',sans-serif}
  &#60/style&#62
&#60/head&#62</code></pre>
![text](https://github.com/hi-choi/web3set/blob/master/wikiImg/img3_15text.PNG)

### **Italic**
* italic : font-style
<pre><code>&#60p style="font-style: italic"&#62Can you see this sentence?&#60/p&#62</code></pre>
![text](https://github.com/hi-choi/web3set/blob/master/wikiImg/img4_15text.PNG)

### **Bold**
* bold : font-weight
<pre><code>&#60p style="font-weight:bold"&#62Can you see this sentence?&#60/p&#62</code></pre>
![text](https://github.com/hi-choi/web3set/blob/master/wikiImg/img5_15text.PNG)

### **text size**
* font-size
<pre><code>&#60p style="font-size:16px"&#62Can you see this sentence?&#60/p&#62
&#60p style="font-size:24px"&#62Can you see this sentence?&#60/p&#62
&#60p style="font-size:32px"&#62Can you see this sentence?&#60/p&#62</code></pre>
![text](https://github.com/hi-choi/web3set/blob/master/wikiImg/img6_15text.PNG)

### **Spacing**
* letter spacing
<pre><code>&#60p style="letter-spacing:10px;"&#62Can you see this sentence?&#60/p&#62
&#60p style="letter-spacing:20px;"&#62Diablo3 : soul reaper&#60/p&#62
&#60p style="letter-spacing:-5px;"&#62Can you see this sentence?&#60/p&#62</code></pre>
![text](https://github.com/hi-choi/web3set/blob/master/wikiImg/img7_15text.PNG)
* word spacing
<pre><code>&#60p style="lword-spacing: 10px;"&#62Can you see this sentence?&#60/p&#62
&#60p style="word-spacing: -5px;"&#62Can you see this sentence?&#60/p&#62
&#60p style="word-spacing: 10px;"&#62The greatest risk is the risk of riskness living&#60/p&#62
&#60p style="word-spacing: -1px;"&#62The greatest risk is the risk of riskness living&#60/p&#62</code></pre>
![text](https://github.com/hi-choi/web3set/blob/master/wikiImg/img8_15text.PNG)

### **indent**
* text-indent
<pre><code>&#60p style="text-indent: 10px;"&#62The greatest risk is the risk of riskness living&#60/p&#62</code></pre>
![text](https://github.com/hi-choi/web3set/blob/master/wikiImg/img13_15text.PNG)

### **Text alignment**
* text-align : left, right, center, justify
* it only works for block elements
<pre><code>&#60p style="text-align:right;"&#62Can you see this sentence?&#60/p&#62
&#60p style="text-align:center;"&#62Can you see this sentence?&#60/p&#62
&#60p style="text-align:left;"&#62Can you see this sentence?&#60/p&#62
&#60p style="text-align:justify"&#62Morbi facilisis, metus vel faucibus maximus, metus diam porttitor felis, ac mollis sem risus sed felis. Donec mollis eleifend augue eu aliquam. Donec pretium erat ut ipsum gravida, ac viverra dolor pharetra. Ut finibus congue congue. Integer dui nibh, tristique in mattis sed, tempor eu ligula. Aenean viverra euismod dictum. Etiam ultrices urna ut orci feugiat maximus. Aenean quis arcu tortor. Mauris finibus bibendum fringilla. Nunc vitae ex venenatis, laoreet risus sed, tempor sem.&#60/p&#62</code></pre>
![text](https://github.com/hi-choi/web3set/blob/master/wikiImg/img9_15text.PNG)


### **line spacing**
* line-height
* default : 125%
<pre><code>&#60p style="line-height:3"&#62Morbi facilisis, metus vel faucibus maximus, metus diam porttitor felis, ac mollis sem risus sed felis. Donec mollis eleifend augue eu aliquam. Donec pretium erat ut ipsum gravida, ac viverra dolor pharetra. Ut finibus congue congue. Integer dui nibh, tristique in mattis sed, tempor eu ligula. Aenean viverra euismod dictum. Etiam ultrices urna ut orci feugiat maximus. Aenean quis arcu tortor. Mauris finibus bibendum fringilla. Nunc vitae ex venenatis, laoreet risus sed, tempor sem.&#60/p&#62</code></pre>
![text](https://github.com/hi-choi/web3set/blob/master/wikiImg/img10_15text.PNG)

### **text decoration**
* text-decoration
<pre><code>    &#60p style="text-decoration: underline"&#62Hello, World!!&#60/p&#62
    &#60p style="text-decoration: overline"&#62Hello, World!!&#60/p&#62
    &#60p style="text-decoration: line-through"&#62Hello, World!!&#60/p&#62</code></pre>
![text](https://github.com/hi-choi/web3set/blob/master/wikiImg/img11_15text.PNG)

### **text shadow**
* You can apply a shadow effect using the text-shadow property.
* text-shadow : left/right    up/down    degree of blur   color
<pre><code>&#60h3 style="text-shadow: 5px 5px 5px violet"&#62Hello, World!!&#60/h3&#62
&#60h3 style="color:white; text-shadow: 5px 5px 5px black"&#62Hello, World!!&#60/h3&#62
&#60h3 style="color:white; text-shadow: 0px 0px 5px black"&#62Hello, World!!&#60/h3&#62</code></pre>
![text](https://github.com/hi-choi/web3set/blob/master/wikiImg/img12_15text.PNG)
---------------------------
Code
----
html : [15text.html](https://github.com/hi-choi/web3set/blob/master/15text.html) <br>

Note
----
The contents of the Paragraph Tag use the contents of the lorem ipsum of the lipsum.com site.

[Previous Document](https://github.com/hi-choi/web3set/wiki)