
Selector
=======================
Document
---
selector : It means a method of selecting the object to apply the css style.

### **element/tag selector**
* Apply style to specific html tag.
<pre><code>&#60p>Cay you see this sentence?&#60/p&#62</code></pre>
<pre><code>p {color:red;}</code></pre>

### **ID selector**
* Apply style to specific element given by id.
* The object to which the style is applied must have a name defined with the id attribute.
* When designating a selector, it must be defined as'#id name'
<pre><code>&#60p id="One">Cay you see this sentence?&#60/p&#62</code></pre>
<pre><code>#One {color:blue;}</code></pre>

### **class selector**
* Apply a specific style to multiple elements.
* The selector is specified as'.class name'.
* Objects to which the style is applied use the class attribute.
<pre><code>&#60p class="Two">Cay you see this sentence?&#60/p&#62</code></pre>
<pre><code>.Two {color:green;}</code></pre>

### **group selector**
* You specify the style at once through multiple selectors.
* Each selector is defined by separating it with ','.
<pre><code>&#60h3&#62Cay you see this sentence?&#60/h3&#62
&#60h4&#62Cay you see this sentence?&#60/h4&#62
&#60h5&#62Cay you see this sentence?&#60/h5&#62</code></pre>
<pre><code>h3,h4,h5 {font-weight:normal; margin:0;}</code></pre>

### **Descendant selector**
* Apply style to all sub-elements based on a specific element
* However, the upper element and the lower element are declared by separating them with spaces.
<pre><code>&#60ol&#62Wish list&#60/ol&#62
&#60li&#62playstation&#60/li&#62
&#60li&#62x-box&#60/li&#62
&#60li&#62switch&#60/li&#62</code></pre>
<pre><code>ol li {background: yellow;}</code></pre>

---------------------------
Code
----
html : [13selector.html](https://github.com/hi-choi/web3set/blob/master/13selector.html) <br>

Note
----

[Previous Document](https://github.com/hi-choi/web3set/wiki)