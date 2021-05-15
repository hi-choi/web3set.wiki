
Semantic tag
=======================
Document
---
### display
* Determine how the element will look.
* This can be specified using the display attribute.

* **Block**
  * It is always placed on a new row and the width is automatically set to 100%.
  * p, h1~h6, hr, ul, ol, div, form
<pre>
<code>&#60p style="border:1px solid red"&#62Can you this sentence?&#60/p&#62
&#60p style="border:1px solid blue"&#62Can you this sentence?&#60/p&#62</code></pre>
![semantic tag](https://github.com/hi-choi/web3set/blob/master/wikiImg/img1_08%EC%8B%9C%EB%A7%A8%ED%8B%B1%ED%83%9C%EA%B7%B8.PNG)

* **Inline**
  * The width is set to variable according to the content of the tag.
  * When you add a new element, it is placed after the basic element.
  * The size and width cannot be arbitrarily adjusted!
  * strong, sub, em, marker, a, mg, span
<pre>
<code>&#60a href="#" style="border:1px solid red"&#62Naver&#60/a&#62
&#60a href="#" style="border:1px solid green"&#62Daum&#60/a&#62
&#60a href="#" style="border:1px solid blue"&#62Google&#60/a&#62</code></pre>
![semantic tag](https://github.com/hi-choi/web3set/blob/master/wikiImg/img2_08%EC%8B%9C%EB%A7%A8%ED%8B%B1%ED%83%9C%EA%B7%B8.PNG)

### **Grouping Tag**
* It is used to group and arrange other html elements.
* Use the div tag to group block tags together and the span tag to group inline tags together.
* Used to apply the same style to multiple elements or to place them in a specific position on the screen.
* div, span
<pre>
<code>&#60div&#62
  &#60h1 style="color:blue"&#62WWW&#60/h1&#62
  &#60p style="color:blue"&#62World Wide Web&#60/p&#62
&#60/div&#62</code></pre>
![semantic tag](https://github.com/hi-choi/web3set/blob/master/wikiImg/img3_08%EC%8B%9C%EB%A7%A8%ED%8B%B1%ED%83%9C%EA%B7%B8.PNG)

### **Layout**
* It means placing various components in a specific space in a nice and effective way.
* table
  * Compose a complex layout by making an infinite number of tables in a table.
  * There is a problem in mass production of spaghetti codes.
  * A Wiziwick tool like Dreamweaver is essential.
* div + css
  * Combined with css, you can compose layouts without complicated code.
  * The names of elements constituting the layout are not unified.
<pre><code>&#60div id="header"&#62Top area of the page&#60/div&#62
&#60div id="nav"&#62Top menu&#60/div&#62
&#60div id="container"&#62
  &#60div id="aside"&#62Left Menu&#60/div&#62
  &#60div id="article"&#62Main Area&#60/div&#62
  &#60div id="ad"&#62Advertising area&#60/div&#62
&#60/div&#62
&#60div id="footer"&#62Bottom area of the page&#60/div&#62</code></pre>
![semantic tag](https://github.com/hi-choi/web3set/blob/master/wikiImg/img4_08%EC%8B%9C%EB%A7%A8%ED%8B%B1%ED%83%9C%EA%B7%B8.PNG)

* Semantic tag
  * Separate tags are provided for layout configuration.
    * header : html header area <br> 
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ex) logo, search box, simple menu
    * nav : html common menu area definition
    * section : html body(document) area definition
    * article : independent content within the body(document) area.
    * aside : text areas other than the html body <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ex) menu, advertisement display
    * footer : html footer area definition <br>
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; ex) copyright, address, administrator email
<pre><code>&#60header&#62Top area of the page&#60/header&#62
&#60nav&#62Top menu&#60/nav&#62
&#60div&#62
  &#60aside&#62Left Menu&#60/aisde&#62
  &#60section&#62&#60article&#62Main Area&#60/article&#62&#60/section&#62
  &#60aside id="ad"&#62Advertising area&#60/aside&#62
&#60/div&#62
&#60footer&#62Bottom area of the page&#60/footer&#62</code></pre>
![semantic tag](https://github.com/hi-choi/web3set/blob/master/wikiImg/img4_08%EC%8B%9C%EB%A7%A8%ED%8B%B1%ED%83%9C%EA%B7%B8.PNG)
---------------------------
Code
----
html : [08시맨틱태그.html](https://github.com/hi-choi/web3set/blob/master/08%EC%8B%9C%EB%A7%A8%ED%8B%B1%ED%83%9C%EA%B7%B8.html) <br>

Note
----

[Previous Document](https://github.com/hi-choi/web3set/wiki)