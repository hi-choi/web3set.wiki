
How To Use CSS
=======================
Document
---
css : Language used to define how html elements look in various media (web/mobile/PC/TV, etc.)
* selector : html element to apply css
* Declaration
  * The part that defines one or more styles
  * Consist of attribute name and attribute value
  * When one declaration ends, it ends with ;
* How to apply style
  * inline : Apply style using style attribute of each tag
<pre>
<code>&#60h1&#62hello CSS&#60/h1&#62
 &#60h2&#62Inline Style&#60/h2&#62
 &#60p style="color:red"&#62Cay you see this text?&#60/p&#62</code>
</pre>
  * embeded : Define style in style block in head tag
<pre>
<code>&#60head&#62
  &#60meta charset="UTF-8"&#62
  &#60title&#62hellocss&#60/title&#62
  &#60style&#62
     .embeded {color:blue; font-weight:bold;}
  &#60/style&#62
&#60/head&#62
&#60body&#62
  &#60h2&#62Embeded Style&#60/h2&#62
  &#60p class="embeded"&#62Cay you see this text?&#60/p&#62
&#60/body&#62</code>
</pre>
  * external
    * Define style in independent css file
    * Designate css file with link tag in head tag
    * Apply style with selector
<pre>
<code>&#60head&#62
  &#60meta charset="UTF-8"&#62
  &#60title&#62hellocss&#60/title&#62
  &#60link href="../css/12hellocss.css" rel="stylesheet" type="text/css" &#62
&#60/head&#62
&#60body&#62
  &#60h2&#62External Style&#60/h2&#62
  &#60p class="external"&#62Cay you see this text?&#60/p&#62
&#60/body&#62</code>
</pre>
<pre>
<code>.external{
    color:green;
    font-style:italic;
}</code>
</pre>



---------------------------
Code
----
html : [12hellocss.css](https://github.com/hi-choi/web3set/blob/master/12hellocss.html)
css : [12hellocss.css](https://github.com/hi-choi/web3set/blob/master/css/12hellocss.css)

Note
----

[Previous Document](https://github.com/hi-choi/web3set/wiki)