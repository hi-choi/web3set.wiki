Welcome to the web3set wiki!
It covers the web front-end languages HTML5, CSS3, and JAVASCRIPT.<br>
In addition, it covers bootstraps.

***
# **HTML5**
## 1. HTML document structure
Basic structure of html document <br>
* Please refer to the [link](01helloDocument) for details.
* Example File : [01helloV2.html](https://github.com/hi-choi/web3set/blob/master/01helloV2.html)


## 2. Letter tag
**Title tag** : h1, h2, h3, h4, h5, h6 <br>
**Paragraph tag** : p, span, pre <br>
**Line break tag** : br <br>
**Horizon tag** : hr <br>
* Please refer to the [link](02letterDocument) for details.
* Example File : [02글자태그V2.html](https://github.com/hi-choi/web3set/blob/master/02%EA%B8%80%EC%9E%90%ED%83%9C%EA%B7%B8V2.html)

## 3. Format tag
**Emphasis** : b, strong<br>
**oblique** : em, i <br>
**Highlighting** : mark <br>
**Strikethrough** : del <br>
**Added text** : ins <br>
**Superscript, Subscript** : sub, sup <br>
**Advanced Formula** : latex <br>
**Quote** : q, blockquote <br>
* Please refer to the [link](03서식태그Document) for details.
* Example File : [03서식태그V2.html](https://github.com/hi-choi/web3set/blob/master/03%EC%84%9C%EC%8B%9D%ED%83%9C%EA%B7%B8V2.html)

## 4. Link tag
**a(anchor)** : Tags to create links <br>
**Hypertext** : Text that allows readers to have immediate access from one document to another through hyperlinks.
* External Link
<pre><code>&#60a href = "path"&#62</code></pre>

* Internal Link(Bookmark)
<pre><code>&#60a href = "#name"&#62
&#60a id = "name"&#62</code></pre>
* Example File : [04링크태그.html](https://github.com/hi-choi/web3set/blob/master/04%EB%A7%81%ED%81%AC%ED%83%9C%EA%B7%B8.html)

## 5. List tag
**Unordered list** : ul, li <br>
**Ordered list** : ol, li <br>
**ul tag bullet type** : disc(⦁), circle(∘), squre(￭) <br>
**ol tag bullet type** : 1(1,2,3), a(a,b,c), A(A,B,C), i(ⅰ,ⅱ,ⅲ), I(Ⅰ,Ⅱ,Ⅲ) <br>
<pre><code> &#60ul type="circle"&#62
  &#60li&#62one&#60/li&#62
  &#60li&#62two&#60/li&#62
  &#60li&#62three&#60/li&#62
&#60/ul&#62</code></pre>

<pre><code> &#60ol type="A"&#62
  &#60li&#62one&#60/li&#62
  &#60li&#62two&#60/li&#62
  &#60li&#62three&#60/li&#62
&#60/ol&#62</code></pre>

* Example File : [05목록태그.html](https://github.com/hi-choi/web3set/blob/master/05%EB%AA%A9%EB%A1%9D%ED%83%9C%EA%B7%B8.html)

## 6. Image tag
<pre><code> &#60img src="" alt="" width="" height=""&#62 </code></pre>
**src** : Specifies the image path to be represented in the document. <br>
**alt** : Define what to output on behalf of the image if it fails to load it. <br>
**width, height** : Specify the size of the image. <br>
**figure, figcaption** : Specify image title. <br>
<pre>
<code>&#60figure&#62
 &#60img src=""&#62
 &#60figcaption&#62image1-1&#60/figcaption&#62
&#60/figure&#62</code>
</pre>
* Example File : [06이미지태그.html](https://github.com/hi-choi/web3set/blob/master/06%EC%9D%B4%EB%AF%B8%EC%A7%80%ED%83%9C%EA%B7%B8.html)

## 7. Table tag
**table** : It is a two-dimensional table that organizes various types of data nicely.<br>
* table : Indicate the start and end of the table <br>
* tr : table row <br>
* th, td : table column <br>
* thead, tbody, tfoot : Define the table row area.
* caption : define : table title.
<pre><code>&#60table border="1" cellspacing="0" cellpadding="5"&#62
&#60caption&#62표1-2 학과 테이블&#60/caption&#62
 &#60thead&#62
  &#60tr&#62
    &#60th&#62학과명&#60/th&#62
    &#60th&#62전화번호&#60/th&#62
    &#60th&#62사무실 위치&#60/th&#62
    &#60th&#62학과장&#60/th&#62
  &#60/tr&#62
 &#60/thead&#62
 &#60tbody&#62
  &#60tr&#62
    &#60td&#62컴퓨터공학&#60/td&#62
    &#60td&#62 123-4567-8901 &#60/td&#62
    &#60td&#62 E동 2층 &#60/td&#62
    &#60td&#62 504 &#60/td&#62
  &#60/tr&#62
  &#60tr&#62
    &#60td&#62컴퓨터공학&#60/td&#62
    &#60td&#62 123-4567-8901 &#60/td&#62
    &#60td&#62 E동 2층 &#60/td&#62
    &#60td&#62 504 &#60/td&#62
  &#60/tr&#62
&#60/tbody&#62
&#60/table&#62</code></pre>
* colspan : Used when combining columns (Direction : horizontal)
* rowspan : Used when combining rows (Direction : vertical)
<pre><code>&#60table border="1" width="350"&#62
&#60tr height="35"&#62
    &#60td colspan="5"&#62 1 &#60/td&#62
    &#60!--&#60td&#62 2 &#60/td&#62--&#62
    &#60!--&#60td&#62 3 &#60/td&#62--&#62
    &#60!--&#60td&#62 4 &#60/td&#62--&#62
    &#60!--&#60td&#62 5 &#60/td&#62--&#62
&#60/tr&#62
&#60tr&#62
    &#60td colspan="5"&#62 2 &#60/td&#62
    &#60!--&#60td&#62 2 &#60/td&#62--&#62
    &#60!--&#60td&#62 3 &#60/td&#62--&#62
    &#60!--&#60td&#62 4 &#60/td&#62--&#62
    &#60!--&#60td&#62 5 &#60/td&#62--&#62
&#60/tr&#62
&#60tr&#62
    &#60td rowspan="3"&#62 3 &#60/td&#62
    &#60td rowspan="3"&#62 4 &#60/td&#62
    &#60td&#62 5 &#60/td&#62
    &#60td&#62 6 &#60/td&#62
    &#60td&#62 7 &#60/td&#62
&#60/tr&#62
&#60tr&#62
    &#60!--&#60td&#62 1 &#60/td&#62--&#62
    &#60!--&#60td&#62 2 &#60/td&#62--&#62
    &#60td colspan="2"&#62 8 &#60/td&#62
    &#60!--&#60td&#62 4 &#60/td&#62 --&#62
    &#60td&#62 9 &#60/td&#62
&#60/tr&#62
&#60tr&#62
    &#60!--&#60td&#62 1 &#60/td&#62--&#62
    &#60!--&#60td&#62 2 &#60/td&#62--&#62
    &#60td colspan="3"&#62 10 &#60/td&#62
    &#60!--&#60td&#62 4 &#60/td&#62 --&#62
    &#60!--&#60td&#62 5 &#60/td&#62 --&#62
&#60/tr&#62
&#60/table&#62</code></pre>
* Please refer to the [link](07테이블태그Document) for details.
* Example File : [07테이블태그.html](https://github.com/hi-choi/web3set/blob/master/07%ED%85%8C%EC%9D%B4%EB%B8%94%ED%83%9C%EA%B7%B8.html)
## 8. Semantic tags
## 9. Form tag, 11.html5form
## 10. join 

***
# CSS3
1. How to use CSS
2. css selector
3. box style
4. text style
5. background style
6. table style
7. layout style

***
# JavaScript


***
# Bootstrap 
## 1. Bootstrap Layout<br>
* Please refer to the [link](21layoutDocument) for details.
* Example File : [21layoutV2.html](https://github.com/hi-choi/web3set/blob/master/21layoutV2.html)
## 2. Bootstrap Typo<br>
* Please refer to the [link](22typoDocument) for details.
* Example File : [22typoV2.html](https://github.com/hi-choi/web3set/blob/master/22typoV2.html)
## 3. Bootstrap Image<br>
* Please refer to the [link](23imageDocument) for details.
* Example File : [23imageV2.html](https://github.com/hi-choi/web3set/blob/master/23imageV2.html)
## 4. Bootstrap Table<br>
* Please refer to the [link](24tableDocument) for details.
* Example File : [24tableV2.html](https://github.com/hi-choi/web3set/blob/master/24tableV2.html)
## 5. Bootstrap Form<br>
* Please refer to the [link](25formDocument) for details.
* Example File : [25formV2.html](https://github.com/hi-choi/web3set/blob/master/25formV2.html)
## 6. Bootstrap Components<br>
* Please refer to the [link](05목록태그Document) for details.
* Example File : [26compV2.html](https://github.com/hi-choi/web3set/blob/master/26compV2.html)

***
# Example
## 1. Create Membership Form<br>
use only HTML5 <br>
[Code](https://github.com/hi-choi/web3set/blob/master/10join.html) <br>
[Output screen image](https://github.com/hi-choi/web3set/blob/master/wikiImg/img1_example.PNG)<br>

## 2. Basic Layout <br>
use HTML5, CSS3
layout1 <br>
[Code](#) <br>
[Output screen image](#) <br>
layout2 <br>
[Code](#) <br>
[Output screen image](#) <br>

## 3. SemiProject 1
use HTML5, CSS3, JavaScript

## 4. SemiProject 2
use Bootstrap, JavaScript