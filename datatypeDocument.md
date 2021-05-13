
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
<pre><code>let nullOne=null;
document.write("&#60p&#62"+nullOne+"&#60/p&#62");</code></pre>
![nullDatatype](https://github.com/hi-choi/web3set/blob/master/wikiImg/img2_28datatype.PNG)

* object
  * Assign multiple type values to a single variable.
  * property : variables that make up the object
    * To access an object property, use **_objectName.propertyName_**
  * method : function
    * To access an object function, use **_objectName.functionName_**
  * When calling an object that does not exist, **_undefined_** is displayed.
<pre>
<code>let person = {name:'Tom', kor:99, eng:98, mat:99};
document.write("&#60p&#62"+person+"&#60/p&#62");
document.write("&#60p&#62"+person.name+"&#60/p&#62");
document.write("&#60p&#62"+person.kor+"&#60/p&#62");
document.write("&#60p&#62"+person.eng+"&#60/p&#62");
document.write("&#60p&#62"+person.mat+"&#60/p&#62");</code>
</pre>
![objectDatatype](https://github.com/hi-choi/web3set/blob/master/wikiImg/img1_28datatype.PNG)

### **Data type conversion**
  * JavaScript is flexible in type checking of variables (weakly typed)
  * In other words, you can assign a different type of value to a variable that has already been declared.
<pre><code>let one=123;
document.write("&#60p&#62"+one+"&#60/p&#62");
one = 'Hello';
document.write("&#60p&#62"+one+"&#60/p&#62");
</code></pre>
![dataTypeConversion](https://github.com/hi-choi/web3set/blob/master/wikiImg/img3_28datatype.PNG)

  * number to string (auto)
<pre><code>let two= 10+'Hello';
document.write("&#60p&#62"+two+"&#60/p&#62");
</code></pre>
![dataTypeConversion](https://github.com/hi-choi/web3set/blob/master/wikiImg/img4_28datatype.PNG)

  * string to number (auto)
<pre><code>let three= '3' * '5';
document.write("&#60p&#62"+three+"&#60/p&#62");
</code></pre>
![dataTypeConversion](https://github.com/hi-choi/web3set/blob/master/wikiImg/img5_28datatype.PNG)

  * NaN output when conversion to letters or numbers fails
    * NaN : Not a Number
<pre><code>let four = 'World' - 999;
document.write("&#60p&#62"+four+"&#60/p&#62");
</code></pre>
![dataTypeConversion](https://github.com/hi-choi/web3set/blob/master/wikiImg/img6_28datatype.PNG)

  * Number, String, parseInt, parseFloat
<pre><code>document.write("&#60p&#62"+Number('123')+"&#60/p&#62");
document.write("&#60p&#62"+String(123)+"&#60/p&#62");
document.write("&#60p&#62"+parseInt('123')+"&#60/p&#62");
document.write("&#60p&#62"+parseFloat('123')+"&#60/p&#62");</code></pre>
![dataTypeConversion](https://github.com/hi-choi/web3set/blob/master/wikiImg/img7_28datatype.PNG)

  * Number vs parseInt
    Ex1) When converting 001
<pre><code>document.write("&#60p&#62"+Number('001')+"&#60/p&#62");
document.write("&#60p&#62"+parseInt('001')+"&#60/p&#62");</code></pre>
![dataTypeConversion](https://github.com/hi-choi/web3set/blob/master/wikiImg/img8_28datatype.PNG)

   Ex2) When converting 2021년
<pre><code>document.write("&#60p&#62"+Number('2021년')+"&#60/p&#62");
document.write("&#60p&#62"+parseInt('2021년')+"&#60/p&#62");</code></pre>
![dataTypeConversion](https://github.com/hi-choi/web3set/blob/master/wikiImg/img9_28datatype.PNG)

   Ex3) When converting 총32500원
<pre><code>document.write("&#60p&#62"+Number('총32500원')+"&#60/p&#62");
document.write("&#60p&#62"+parseInt('총32500원')+"&#60/p&#62");;</code></pre>
![dataTypeConversion](https://github.com/hi-choi/web3set/blob/master/wikiImg/img10_28datatype.PNG)

### **Operator**
  * Increase(++) and Decrease(--)
<pre><code>let x = 10; y=10;
//++x + 3 =&#62 11+3
document.write("&#60p&#62"+(++x+3)+"&#60/p&#62");
//x++ + 3 =&#62 10+3
x=10;
document.write("&#60p&#62"+(x+++3)+"&#60/p&#62");
</code></pre>
![operator](https://github.com/hi-choi/web3set/blob/master/wikiImg/img11_28datatype.PNG)

  * Equality(==) and Identity(===)
    * equality : Check whether the values match.
    * identity : Check for the equality of values and types.
<pre><code>let a=3, b=3, c='3';
document.write("&#60p&#62"+(a==b)+"&#60/p&#62");
document.write("&#60p&#62"+(a===b)+"&#60/p&#62");
document.write("&#60p&#62"+(a==c)+"&#60/p&#62"); // Automatic conversion
document.write("&#60p&#62"+(a===c)+"&#60/p&#62");</code></pre>
![operator](https://github.com/hi-choi/web3set/blob/master/wikiImg/img12_28datatype.PNG)

  * typeof()
    * Check about variable types;
<pre><code>let a=3;
let c='3';
let str1 = "Hello, World!!";
let person = {name:'Tom', kor:99, eng:98, mat:99};
document.write("&#60p&#62"+typeof(a)+"&#60/p&#62"); 
document.write("&#60p&#62"+typeof(c)+"&#60/p&#62");
document.write("&#60p&#62"+typeof(str1)+"&#60/p&#62");
document.write("&#60p&#62"+typeof(person)+"&#60/p&#62");</code></pre>
![operator](https://github.com/hi-choi/web3set/blob/master/wikiImg/img13_28datatype.PNG)

---------------------------
Code
----
html : [27javascript.html](https://github.com/hi-choi/web3set/blob/master/27javascript.html) <br>
js : [hello.js](https://github.com/hi-choi/web3set/blob/master/js/hello.js) <br>

Note
----

[Previous Document](https://github.com/hi-choi/web3set/wiki)