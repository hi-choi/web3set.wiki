
TABLE TAG
=======================
Document
---
**table** : It is a two-dimensional table that organizes various types of data nicely.<br>
* table : Indicate the start and end of the table <br>
* tr : table row <br>
* th, td : table column <br>
* thead, tbody, tfoot : Define the table row area.
* caption : define : table title.
<pre><code>&#60table border="1" cellspacing="0" cellpadding="5"&#62
&#60caption&#62표1-2 학과 테이블&#60/caption&#62
 &#60thead&#62
  &#60tr&#62
    &#60th&#62학과명&#60/th&#62
    &#60th&#62전화번호&#60/th&#62
    &#60th&#62사무실 위치&#60/th&#62
    &#60th&#62학과장&#60/th&#62
  &#60/tr&#62
 &#60/thead&#62
 &#60tbody&#62
  &#60tr&#62
    &#60td&#62컴퓨터공학&#60/td&#62
    &#60td&#62 123-4567-8901 &#60/td&#62
    &#60td&#62 E동 2층 &#60/td&#62
    &#60td&#62 504 &#60/td&#62
  &#60/tr&#62
  &#60tr&#62
    &#60td&#62컴퓨터공학&#60/td&#62
    &#60td&#62 123-4567-8901 &#60/td&#62
    &#60td&#62 E동 2층 &#60/td&#62
    &#60td&#62 504 &#60/td&#62
  &#60/tr&#62
&#60/tbody&#62
&#60/table&#62</code></pre>
![table1](https://github.com/hi-choi/web3set/blob/master/wikiImg/img1_07%ED%85%8C%EC%9D%B4%EB%B8%94%ED%83%9C%EA%B7%B8.PNG)
* colspan : Used when combining columns (Direction : horizontal)
* rowspan : Used when combining rows (Direction : vertical)
<pre><code>&#60table border="1" width="350"&#62
&#60tr height="35"&#62
    &#60td colspan="5"&#62 1 &#60/td&#62
    &#60!--&#60td&#62 2 &#60/td&#62--&#62
    &#60!--&#60td&#62 3 &#60/td&#62--&#62
    &#60!--&#60td&#62 4 &#60/td&#62--&#62
    &#60!--&#60td&#62 5 &#60/td&#62--&#62
&#60/tr&#62
&#60tr&#62
    &#60td colspan="5"&#62 2 &#60/td&#62
    &#60!--&#60td&#62 2 &#60/td&#62--&#62
    &#60!--&#60td&#62 3 &#60/td&#62--&#62
    &#60!--&#60td&#62 4 &#60/td&#62--&#62
    &#60!--&#60td&#62 5 &#60/td&#62--&#62
&#60/tr&#62
&#60tr&#62
    &#60td rowspan="3"&#62 3 &#60/td&#62
    &#60td rowspan="3"&#62 4 &#60/td&#62
    &#60td&#62 5 &#60/td&#62
    &#60td&#62 6 &#60/td&#62
    &#60td&#62 7 &#60/td&#62
&#60/tr&#62
&#60tr&#62
    &#60!--&#60td&#62 1 &#60/td&#62--&#62
    &#60!--&#60td&#62 2 &#60/td&#62--&#62
    &#60td colspan="2"&#62 8 &#60/td&#62
    &#60!--&#60td&#62 4 &#60/td&#62 --&#62
    &#60td&#62 9 &#60/td&#62
&#60/tr&#62
&#60tr&#62
    &#60!--&#60td&#62 1 &#60/td&#62--&#62
    &#60!--&#60td&#62 2 &#60/td&#62--&#62
    &#60td colspan="3"&#62 10 &#60/td&#62
    &#60!--&#60td&#62 4 &#60/td&#62 --&#62
    &#60!--&#60td&#62 5 &#60/td&#62 --&#62
&#60/tr&#62
&#60/table&#62</code></pre>
![table2](https://github.com/hi-choi/web3set/blob/master/wikiImg/img2_07%ED%85%8C%EC%9D%B4%EB%B8%94%ED%83%9C%EA%B7%B8.PNG)
---------------------------
Code
----
html : [07테이블태그.html](https://github.com/hi-choi/web3set/blob/master/07%ED%85%8C%EC%9D%B4%EB%B8%94%ED%83%9C%EA%B7%B8.html)

Note
----

[Previous Document](https://github.com/hi-choi/web3set/wiki)