
Data Type
=======================
Document
---
### **Type**
* number
<pre><code>let num1 = 123;
let num2 = 456.123;
let num3 = 10e3; // 10*10*10</code></pre>

* string
<pre><code>let str1 = "H";
let str2 = "Hello, World";</code></pre>

* boolean
<pre><code>let bool1 = "10>5";
let bool2 = "10<5";</pre>

* null
  * If the target type is not set and there is no value, null is output.
<pre><code>let nullOne=null;</pre>

* object
  * Assign multiple type values to a single variable.
  * property : variables that make up the object
    * To access an object property, use **_objectName.propertyName_**
  * method : function
    * To access an object function, use **_objectName.functionName_**
  * When calling an object that does not exist, **_undefined_** is displayed.




### **Data type conversion**
  * **alert('content')** : Display in the warning dialog box.
  * **document.write('content')** : Print in browser.
  * **ElementName.innerHtml('content')** : Print to a specific element in the document.
  * **console.log('content')** : Print to the console in the browser.

### **Operator**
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