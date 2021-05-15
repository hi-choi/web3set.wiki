
Form tag
=======================
Document
---
### Form
It refers to a special form (application form) that a user fills out to request some information from the server and get the result.<br>
### Form tag Attribute
  * action : Designates the object to process the data to be transmitted by the client.
  * enctype : type of data sent by the client(How to be encoded)
  * method : Decide how to deliver the client's data to the server
    * post
      * Put it in the http request header and send it to the server.
      * Data is not exposed to the outside.
      * There is an unlimited amount of data that can be transferred.
    * get
      * Adds a query string after url and sends it.
      * Data is exposed to the outside as it is.
      * The size of data that can be transmitted is also limited.
      * It is used when the size of the data is small and it does not matter if it is publicly available.
      * You can send data to the server without a form.<br>
      * Ex) show.jsp?userid=abc&passwd=123
<pre><code>&#60form method="post" name="loginfrm"&#62
&#60/form&#62
</code></pre>    
### Form elements
  * label
    * A tag used to name the form
    * The id value of the related input element must be specified using the'for' attribute.
  * input
    * Tag used when receiving data from user
    * placeholder : Default assignment
    * type : Defines the type of data to be entered.
      * text, password : character data
      * textarea : bulk text data
      * radio, checkbox, select : multi-select data
      * number, range, color, date, time, email, tel, search
    * name : The name of the data to be used when transmitting to the server
    * required : Specify the items that must be entered
    * min/max : Specify the minimum/maximum value when entering a number
    * pattern
      * Checks whether the value entered in the form satisfies the appropriate rules.
      * The check expression is defined as a regular expression.
    * disabled : Prevents the user from using the form element.
    * readonly : Prevents the user from using the form element.
      * However, when submitting, the form element is also sent to the server. 

### Input tag's **Type Attribute**
* text, password
<pre><code>&#60div&#62아이디 : &#60input type="text" name="uid"&#62&#60/div&#62
&#60div&#62비밀번호 : &#60input type="password" name="pwd"&#62&#60/div&#62</code></pre>
![form tag](https://github.com/hi-choi/web3set/blob/master/wikiImg/img1_09%ED%8F%BC%ED%83%9C%EA%B7%B8.PNG)

* radio
<pre><code>&#60div&#62성별 :
  &#60input type="radio" name="gender" value="m"&#62남
  &#60input type="radio" name="gender" value="f"&#62여
&#60/div&#62</code></pre>
![form tag](https://github.com/hi-choi/web3set/blob/master/wikiImg/img2_09%ED%8F%BC%ED%83%9C%EA%B7%B8.PNG)

* checkbox
<pre><code>&#60div&#62취미 :
  &#60input type="checkbox" name="hobby" value="book"&#62독서
  &#60input type="checkbox" name="hobby" value="trip"&#62여행
  &#60input type="checkbox" name="hobby" value="sports"&#62운동
  &#60input type="checkbox" name="hobby" value="mchoco"&#62민트초코
&#60/div&#62</code></pre>
![form tag](https://github.com/hi-choi/web3set/blob/master/wikiImg/img3_09%ED%8F%BC%ED%83%9C%EA%B7%B8.PNG)

* select
<pre><code>&#60div&#62전화번호 :
  &#60select name="hp1"&#62&#60option&#62-국번-&#60/option&#62
      &#60option&#62 010 &#60/option&#62
      &#60option&#62 011 &#60/option&#62
      &#60option&#62 016 &#60/option&#62
  &#60/select&#62 -
  &#60input type="text" name="hp2" size="5"&#62 -
  &#60input type="text" name="hp3" size="5"&#62
&#60/div&#62</code></pre>
![form tag](https://github.com/hi-choi/web3set/blob/master/wikiImg/img4_09%ED%8F%BC%ED%83%9C%EA%B7%B8.PNG)

* textarea
<pre><code>&#60div&#62자기소개:&#60textarea name="intro" cols="50" rows="10"&#62&#60/textarea&#62&#60/div&#62</code></pre>
![form tag](https://github.com/hi-choi/web3set/blob/master/wikiImg/img5_09%ED%8F%BC%ED%83%9C%EA%B7%B8.PNG)

* date
* time
* number
* email
* url
* tel

### Input tag's placeholder Attribute
### Input tag's required Attribute
### Input tag's readonly Attribute
### Input tag's min/max Attribute
### Input tag's pattern Attribute

---------------------------
Code
----
html : [09폼태그.html](https://github.com/hi-choi/web3set/blob/master/09%ED%8F%BC%ED%83%9C%EA%B7%B8.html) <br>
html : [11html5form.html](https://github.com/hi-choi/web3set/blob/master/11html5form.html) <br>
Note
----

[Previous Document](https://github.com/hi-choi/web3set/wiki)