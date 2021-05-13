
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
<pre>
<code>let person = {name:'혜교', kor:99, eng:98, mat:99};
document.write("&#60p&#62"+person+"&#60/p&#62");
document.write("&#60p&#62"+person.name+"&#60/p&#62");
document.write("&#60p&#62"+person.kor+"&#60/p&#62");
document.write("&#60p&#62"+person.eng+"&#60/p&#62");
document.write("&#60p&#62"+person.mat+"&#60/p&#62");</code>
</pre>



### **Data type conversion**
  * **alert('content')** : Display in the warning dialog box.
  * **document.write('content')** : Print in browser.
  * **ElementName.innerHtml('content')** : Print to a specific element in the document.
  * **console.log('content')** : Print to the console in the browser.

### **Operator**
  * inline
    * Execute using script tag inside head or body tags
    * Execute when a specific event occurs by using the attribute starting with onxxx

---------------------------
Code
----
html : [27javascript.html](https://github.com/hi-choi/web3set/blob/master/27javascript.html) <br>
js : [hello.js](https://github.com/hi-choi/web3set/blob/master/js/hello.js) <br>

Note
----

[Previous Document](https://github.com/hi-choi/web3set/wiki)