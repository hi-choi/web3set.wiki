
How To Use JavaScript
=======================
Document
---
JavaScript : Programming language designed to dynamically control web documents
### **Basic Grammer**
  * Similar to c or Java
  * remark(or comment) : //, /**/
  * String literal : "", ''
  * Identifier definition : var, let

### **Output Statement**
  * **alert('content')** : Display in the warning dialog box.
  * **document.write('content')** : Print in browser.
  * **ElementName.innerHtml('content')** : Print to a specific element in the document.
  * **console.log('content')** : Print to the console in the browser.

### **How to apply style**
  * inline
    * Execute using script tag inside head or body tags
    * Execute when a specific event occurs by using the attribute starting with onxxx
<pre>
<code>&#60head&#62
  &#60script&#62
    //javascript code
  &#60/script&#62
&#60/head&#62</code>
</pre>

<pre>
<code>&#60body&#62
  &#60script&#62
    //javascript code
  &#60/script&#62
&#60/body&#62</code>
</pre>

<pre><code>&#60div&#62&#60button type="button" onclick="alert('Hello, World!!')"&#62Click!&#60/button&#62&#60/div&#62</code></pre>
  * external
    * Define style in independent js file
    * By using the src attribute of the script tag, you can designate a separately created js file.
    * The declaration position is designated at the end of the body.
<pre>
<code>&#60body&#62
  &#60script src="js/hello.js"&#62&#60/script&#62
&#60/body&#62</code>
</pre>
<pre>
<code>//javascript code
alert('Hello, World from js');</code></pre>

---------------------------
Code
----
html : [27javascript.html](https://github.com/hi-choi/web3set/blob/master/27javascript.html) <br>
js : [hello.js](https://github.com/hi-choi/web3set/blob/master/js/hello.js) <br>

Note
----

[Previous Document](https://github.com/hi-choi/web3set/wiki)