
LETTER TAG
=======================
Document
---

* Title Tag 
  * h(heading, 1~6)
  * h1, h2, h3, h4, h5, h6
  * 숫자가 높을수록 글자의 크기가 큼
<pre>
<code>&#60h1&#62 제목1 &#60h1&#62
&#60h2&#62 제목2 &#60h2&#62
&#60h3&#62 제목3 &#60h3&#62
&#60h4&#62 제목4 &#60h4&#62
&#60h5&#62 제목5 &#60h5&#62
&#60h6&#62 제목6 &#60h6&#62 </code> 
</pre>

* Paragraph Tag
  * p(paragraph), span, pre
  * p와 span은 줄바꿈과 공백문자가 반영되지 않음
  * pre는 줄바꿈과 공백문자가 반영됨
<pre>
<code>&#60p&#62
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Integer tempus erat at lectus bibendum, nec pellentesque ligula egestas.Sed fermentum orci orci, sit amet sollicitudin quam lobortis elementum. Maecenas efficitur tristique turpis, ut iaculis lacus scelerisque ut. 
&#60/p&#62
&#60span&#62
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Integer tempus erat at lectus bibendum, nec pellentesque ligula egestas.Sed fermentum orci orci, sit amet sollicitudin quam lobortis elementum. Maecenas efficitur tristique turpis, ut iaculis lacus scelerisque ut. 
&#60/span&#62
&#60pre&#62
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Integer tempus erat at lectus bibendum, nec pellentesque ligula egestas.
Sed fermentum orci orci, sit amet sollicitudin quam lobortis elementum. Maecenas efficitur tristique turpis, ut iaculis lacus scelerisque ut. 
&#60/pre&#62
</code>
</pre>

* Link Break Tag
  * br : 줄바꿈
  * &nbsp : 공백문자 삽입
<pre>
<code>&#60p&#62
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Integer tempus erat at lectus bibendum, nec pellentesque ligula egestas.&#60br&#62
Sed fermentum orci orci, sit amet sollicitudin quam lobortis elementum. Maecenas efficitur tristique turpis, ut iaculis lacus scelerisque ut. 
&#60/p&#62

&#60p&#62
&#38;nbsp;&#38;nbsp;Lorem ipsum dolor sit amet, consectetur adipiscing elit. Integer tempus erat at lectus bibendum, nec pellentesque ligula egestas.&#60br&#62
Sed fermentum orci orci, sit amet sollicitudin quam lobortis elementum. Maecenas efficitur tristique turpis, ut iaculis lacus scelerisque ut. 
&#60/p&#62
</code></pre>
* Horizon Tag
  * hr
  * 수평선의 길이는 width, 두께는 size, 색상은 color, 그림자 제거는 noshade 속성을 통해 설정 가능
<pre>
<code>&#60hr noshade = "noshade"&#62
&#60hr width = "70%"&#62
&#60hr size="3" noshade="noshade" color = "red"&#62
</code></pre>

---------------------------
Code
----
html : [02글자태그.html](https://github.com/hi-choi/web3set/blob/master/02%EA%B8%80%EC%9E%90%ED%83%9C%EA%B7%B8.html)

Note
----
Paragraph Tag의 내용은 lipsum.com 사이트의 lorem ipsum의 내용을 사용함. 

[이전문서](https://github.com/hi-choi/web3set/wiki)