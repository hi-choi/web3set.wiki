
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

### **Pseudo class selector**
* It does not actually exist in the element, but refers to a selector created by treating the class as if it were declared.
* The declaration method is 'tag name: pseudo class name'.
* There are pseudo-classes applied to the a tag and pseudo-classes that respond to user actions.
* a tag pseudo-class
<pre><code>&#60a href="#"&#62google&#60/a&#62</code></pre>
<pre><code>a:link {text-decoration : none; color : red;}
a:visited {text-decoration: none; color:red;}
a:hover {text-decoration: underline; color:blue;}
a:active {text-decoration: underline; color:orange;}</code></pre>

* reactive pseudo-class
<pre><code>&#60div&#62Id&#60input type="text"&#62&#60/div&#62
&#60div&#62password&#60input type="password"&#62&#60/div&#62/code></pre>
<pre><code>div input:hover {background:yellow;}
div input:focus {background:gold;}</code></pre>

### **structural pseudo-class**
* Select an element at a specific position in the html element hierarchy.
* :first-child, :last-child, :nth-child()
<pre><code>&#60ul&#62Wish list&#60/ul&#62
&#60li&#62playstation&#60/li&#62
&#60li&#62x-box&#60/li&#62
&#60li&#62switch&#60/li&#62</code></pre>
<pre><code>ul li:first-child {color:blue}
ul li:last-child {color:red}ul li:nth-child(odd) {color:green}
ul li:nth-child(2) {color:lime}</code></pre>

### **Attribute selector**
* Styles the element with the specified attribute or specific attribute value.
<pre><code>&#60div&#62Id&#60input type="text"&#62&#60/div&#62
&#60div&#62password&#60input type="password"&#62&#60/div&#62
&#60div&#62gender&#60input type="radio"&#62M
&#60input type="radio"&#62W&#60/div&#62</code></pre>
<pre><code>input[type="text"] {background:yellow;}
input[type="password"] {background:aqua;}
input[type="radio"]:checked {display:none;}</code></pre>

---------------------------
Code
----
html : [13selector.html](https://github.com/hi-choi/web3set/blob/master/13selector.html) <br>

Note
----

[Previous Document](https://github.com/hi-choi/web3set/wiki)