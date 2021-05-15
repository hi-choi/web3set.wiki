
Table
=======================
Document
---
### Size
* width, height
<pre><code>&#60table&#62
 &#60tr&#62 &#60td&#62 1 &#60/td&#62 &#60td&#62 2 &#60/td&#62 &#60td&#62 3 &#60/td&#62 &#60/tr&#62
 &#60tr&#62 &#60td&#62 4 &#60/td&#62 &#60td&#62 5 &#60/td&#62 &#60td&#62 6 &#60/td&#62 &#60/tr&#62
 &#60tr&#62 &#60td&#62 7 &#60/td&#62 &#60td&#62 8 &#60/td&#62 &#60td&#62 9 &#60/td&#62 &#60/tr&#62
&#60/table&#62</code></pre>
<pre><code>table {width:500px;}
td{width:33%;height;30px;}</code></pre>
![table](https://github.com/hi-choi/web3set/blob/master/wikiImg/img1_17table.PNG)

### Border 
* line characteristics : border-width, border-style, border-color, border-radius
* line interval : border-collapse(seperate | collapse | initial | inherit)
<pre><code>&#60table class="tb1"&#62
 &#60tr&#62 &#60td&#62 1 &#60/td&#62 &#60td&#62 2 &#60/td&#62 &#60td&#62 3 &#60/td&#62 &#60/tr&#62
 &#60tr&#62 &#60td&#62 4 &#60/td&#62 &#60td&#62 5 &#60/td&#62 &#60td&#62 6 &#60/td&#62 &#60/tr&#62
 &#60tr&#62 &#60td&#62 7 &#60/td&#62 &#60td&#62 8 &#60/td&#62 &#60td&#62 9 &#60/td&#62 &#60/tr&#62
&#60/table&#62</code></pre>
<pre><code>table {width:500px;}
td{width:33%;height;30px;}
.tb1{border: 1px solid black;
     border-collapse:collapse;}
.tb1 td{border: 1px solid black;}</code></pre>
![table](https://github.com/hi-choi/web3set/blob/master/wikiImg/img2_17table.PNG)

### Sort and Select
* sort : text-align, vertical-align
* Select a specific column : first-child, last-child, nth-child(n)
<pre><code>&#60table&#62
 &#60tr&#62 &#60td&#62 1 &#60/td&#62 &#60td&#62 2 &#60/td&#62 &#60td&#62 3 &#60/td&#62 &#60/tr&#62
 &#60tr&#62 &#60td&#62 4 &#60/td&#62 &#60td&#62 5 &#60/td&#62 &#60td&#62 6 &#60/td&#62 &#60/tr&#62
 &#60tr&#62 &#60td&#62 7 &#60/td&#62 &#60td&#62 8 &#60/td&#62 &#60td&#62 9 &#60/td&#62 &#60/tr&#62
&#60/table&#62</code></pre>
<pre><code>table {width:500px;}
td{width:33%;height;30px;}
.tb2 td{height:100px;}
.tb2 tr:first-child td:first-child{text-align: right;}
.tb2 tr:first-child td:nth-child(2){text-align: center;}

.tb2 tr:nth-child(2) td:first-child{vertical-align:top;}
.tb2 tr:nth-child(2) td:nth-child(2){vertical-align:bottom;}

.tb2 tr:last-child td:first-child{vertical-align:bottom; text-align:center;}
.tb2 tr:last-child td:nth-child(2){vertical-align:top; text-align: center;}</code></pre>
![table](https://github.com/hi-choi/web3set/blob/master/wikiImg/img3_17table.PNG)

### EX1) Striped table
<pre><code>&#60table class="striped"&#62 &#60!-- Striped Table --&#62
  &#60tr&#62&#60td&#62 1 &#60/td&#62 &#60td&#62 2 &#60/td&#62 &#60td&#62 3 &#60/td&#62 &#60/tr&#62
  &#60tr&#62&#60td&#62 4 &#60/td&#62 &#60td&#62 5 &#60/td&#62 &#60td&#62 6 &#60/td&#62 &#60/tr&#62
  &#60tr&#62&#60td&#62 7 &#60/td&#62 &#60td&#62 8 &#60/td&#62 &#60td&#62 9 &#60/td&#62 &#60/tr&#62
  &#60tr&#62&#60td&#62 10 &#60/td&#62 &#60td&#62 11 &#60/td&#62 &#60td&#62 12 &#60/td&#62 &#60/tr&#62
  &#60tr&#62&#60td&#62 13 &#60/td&#62 &#60td&#62 14 &#60/td&#62 &#60td&#62 15 &#60/td&#62 &#60/tr&#62
  &#60tr&#62&#60td&#62 16 &#60/td&#62 &#60td&#62 17 &#60/td&#62 &#60td&#62 18 &#60/td&#62 &#60/tr&#62
&#60/table&#6262</code></pre>
<pre><code>table {width:500px;}
td{width:33%;height;30px;}
.striped { border-collapse : collapse;}
.striped td{ border:1px solid black;}
.striped tr:nth-child(even){ background:aliceblue;}</code></pre>
![table](https://github.com/hi-choi/web3set/blob/master/wikiImg/img4_17table.PNG)

### EX2) Table that changes color when you mouse over it
* The effect of changing the color when the mouse is placed close to the table of EX1 has been added.
* :hover
<pre><code>&#60table class="striped"&#62 &#60!-- Hover Table --&#62
  &#60tr&#62&#60td&#62 1 &#60/td&#62 &#60td&#62 2 &#60/td&#62 &#60td&#62 3 &#60/td&#62 &#60/tr&#62
  &#60tr&#62&#60td&#62 4 &#60/td&#62 &#60td&#62 5 &#60/td&#62 &#60td&#62 6 &#60/td&#62 &#60/tr&#62
  &#60tr&#62&#60td&#62 7 &#60/td&#62 &#60td&#62 8 &#60/td&#62 &#60td&#62 9 &#60/td&#62 &#60/tr&#62
  &#60tr&#62&#60td&#62 10 &#60/td&#62 &#60td&#62 11 &#60/td&#62 &#60td&#62 12 &#60/td&#62 &#60/tr&#62
  &#60tr&#62&#60td&#62 13 &#60/td&#62 &#60td&#62 14 &#60/td&#62 &#60td&#62 15 &#60/td&#62 &#60/tr&#62
  &#60tr&#62&#60td&#62 16 &#60/td&#62 &#60td&#62 17 &#60/td&#62 &#60td&#62 18 &#60/td&#62 &#60/tr&#62
&#60/table&#6262</code></pre>
<pre><code>table {width:500px;}
td{width:33%;height;30px;}
.striped { border-collapse : collapse;}
.striped td{ border:1px solid black;}
.striped tr:nth-child(even){ background:aliceblue;}
.hovered tr:hover {background: indianred;}</code></pre>

* After specifying the':hover' property, if you move the mouse closer to the table of EX1, you can see that the color changes as shown in the picture below.<br><br>
![table](https://github.com/hi-choi/web3set/blob/master/wikiImg/img5_17table.PNG)
---------------------------
Code
----
html : [17table.html](https://github.com/hi-choi/web3set/blob/master/17table.html) <br>

Note
----

[Previous Document](https://github.com/hi-choi/web3set/wiki)