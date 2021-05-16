
Bootstrap Component 
=======================
Document
---
### Alert
* alert
* alert color : alert-success | alert-danger | alert-warning | alert-primary | alert-dark
<pre><code>&#60div class="alert alert-success" role="alert"&#62You can quickly create a responsive web!&#60/div&#62
&#60div class="alert alert-danger" role="alert"&#62You can quickly create a responsive web!&#60/div&#62
</code></pre>
![form](https://github.com/hi-choi/web3set/blob/master/wikiImg/img1_26comp.PNG)

### Badge
* badge
* badge color : alert-success | alert-danger | alert-warning | alert-primary | alert-dark
<pre><code>&#60span class="badge alert-danger"&#62Hot&#60/span&#62
&#60span&#62You can quickly create a responsive web!&#60/span&#62&#60br&#62
&#60span class="badge alert-warning"&#62Warning&#60/span&#62
&#60span&#62You can quickly create a responsive web!&#60/span&#62</code></pre>
![form](https://github.com/hi-choi/web3set/blob/master/wikiImg/img2_26comp.PNG)

### Site path
* breadcrumb, breadcrumb-item
* active : Add in case of current location.
<pre><code>&#60nav aria-label="breradcrumb"&#62
  &#60ol class="breadcrumb"&#62
      &#60li class="breadcrumb-item"&#62&#60a href="#"&#62Home&#60/a&#62&#60/li&#62
      &#60li class="breadcrumb-item"&#62&#60a href="#"&#62Electronics&#60/a&#62&#60/li&#62
      &#60li class="breadcrumb-item"&#62&#60a href="#"&#62Laptop&#60/a&#62&#60/li&#62
      &#60li class="breadcrumb-item"&#62&#60a href="#"&#62Gaming Laptop&#60/a&#62&#60/li&#62
      &#60li class="breadcrumb-item active"&#62RTX 30 Gaming&#60/li&#62
  &#60/ol&#62
&#60/nav&#62</code></pre>
![form](https://github.com/hi-choi/web3set/blob/master/wikiImg/img3_26comp.PNG)

### Button
* btn
* Colored button : btn-primary | btn-danger | btn-dark | btn-warning 
* Unpainted button : btn-outline-primary | btn-outline-danger | btn-outline-dark | btn-outline-warning
<pre><code>&#60div&#62
  &#60button type="button" class="btn btn-primary"&#62버튼1&#60/button&#62
  &#60button type="button" class="btn btn-danger"&#62버튼2&#60/button&#62
  &#60button type="button" class="btn btn-dark"&#62버튼3&#60/button&#62
  &#60button type="button" class="btn btn-warning"&#62버튼4&#60/button&#62
&#60/div&#62
&#60div&#62
  &#60button type="button" class="btn btn-outline-primary"&#62버튼1&#60/button&#62
  &#60button type="button" class="btn btn-outline-danger"&#62버튼2&#60/button&#62
  &#60button type="button" class="btn btn-outline-dark"&#62버튼3&#60/button&#62
  &#60button type="button" class="btn btn-outline-warning"&#62버튼4&#60/button&#62
&#60/div&#62</code></pre>
![form](https://github.com/hi-choi/web3set/blob/master/wikiImg/img4_26comp.PNG)

### Icon
* Bootstrap support icon
  * i tag
  * bi bi-xxx class
  * It can be used after inserting `<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap-icons@1.5.0/font/bootstrap-icons.css">` in the body tag.
<pre><code>&#60div&#62
  &#60i class="bi bi-alarm"&#62&#60/i&#62
  &#60i class="bi bi-alarm" style="font-size:2rem; color:red"&#62&#60/i&#62
&#60/div&#62</code></pre>
![form](https://github.com/hi-choi/web3set/blob/master/wikiImg/img5_26comp.PNG)

* External icon
  * Using Font Awesome
    * It can be used after inserting `&#60link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/font-awesome/4.7.0/css/font-awesome.min.css"&#62` in the head tag.
    * i tag
    * fa fa-xxx class
<pre><code>&#60div&#62
  &#60i class="fa fa-address-card"&#62&#60/i&#62
  &#60i class="fa fa-address-card fa-3x"&#62&#60/i&#62
&#60/div&#62</code></pre>
![form](https://github.com/hi-choi/web3set/blob/master/wikiImg/img6_26comp.PNG)

### Navigation
* Top navigation
  * navbar navbar-expand
  * color : navbar-light bg-light | navbar-dark bg-dark
  * ul : navbar-nav  /  li : nav-item
  * link : nav-link | nav-link active
  * text arrangement : nav-fill w-100
<pre><code>&#60nav class="navbar navbar-expand navbar-light bg-light"&#62
  &#60ul class="navbar-nav nav-fill w-100"&#62
      &#60li class="nav-item"&#62&#60a href="#" class="nav-link active"&#62Intro&#60/a&#62&#60/li&#62
      &#60li class="nav-item"&#62&#60a href="#" class="nav-link"&#62nav1&#60/a&#62&#60/li&#62
      &#60li class="nav-item"&#62&#60a href="#" class="nav-link"&#62nav2&#60/a&#62&#60/li&#62
      &#60li class="nav-item"&#62&#60a href="#" class="nav-link"&#62nav3&#60/a&#62&#60/li&#62
      &#60li class="nav-item"&#62&#60a href="#" class="nav-link"&#62nav4&#60/a&#62&#60/li&#62
  &#60/ul&#62
&#60/nav&#62</code></pre>
![form](https://github.com/hi-choi/web3set/blob/master/wikiImg/img7_26comp.PNG)

<pre><code>&#60nav class="navbar navbar-expand navbar-dark bg-dark"&#62
  &#60ul class="navbar-nav nav-fill w-100"&#62
      &#60li class="nav-item"&#62&#60a href="#" class="nav-link active"&#62Intro&#60/a&#62&#60/li&#62
      &#60li class="nav-item"&#62&#60a href="#" class="nav-link"&#62nav1&#60/a&#62&#60/li&#62
      &#60li class="nav-item"&#62&#60a href="#" class="nav-link"&#62nav2&#60/a&#62&#60/li&#62
      &#60li class="nav-item"&#62&#60a href="#" class="nav-link"&#62nav3&#60/a&#62&#60/li&#62
      &#60li class="nav-item"&#62&#60a href="#" class="nav-link"&#62nav4&#60/a&#62&#60/li&#62
  &#60/ul&#62
&#60/nav&#62</code></pre>
![form](https://github.com/hi-choi/web3set/blob/master/wikiImg/img8_26comp.PNG)

* Bottom navigation
  * pagination, page-item
  * link : page-link
  * navigation disabled : disabled
  * current navigation activation : active
<pre><code>&#60nav&#62
  &#60ul class="pagination justify-content-center"&#62
      &#60li class="page-item disabled"&#62&#60a href="#" class="page-link"&#62 이전 &#60/a&#62&#60/li&#62
      &#60li class="page-item"&#62&#60a href="#" class="page-link"&#62 1 &#60/a&#62&#60/li&#62
      &#60li class="page-item"&#62&#60a href="#" class="page-link bg-warning"&#62 2 &#60/a&#62&#60/li&#62
      &#60li class="page-item"&#62&#60a href="#" class="page-link"&#62 3 &#60/a&#62&#60/li&#62
      &#60li class="page-item"&#62&#60a href="#" class="page-link"&#62 4 &#60/a&#62&#60/li&#62
      &#60li class="page-item active"&#62&#60a href="#" class="page-link"&#62 5 &#60/a&#62&#60/li&#62
      &#60li class="page-item"&#62&#60a href="#" class="page-link"&#62 6 &#60/a&#62&#60/li&#62
      &#60li class="page-item"&#62&#60a href="#" class="page-link"&#62 7 &#60/a&#62&#60/li&#62
      &#60li class="page-item"&#62&#60a href="#" class="page-link"&#62 8 &#60/a&#62&#60/li&#62
      &#60li class="page-item"&#62&#60a href="#" class="page-link"&#62 9 &#60/a&#62&#60/li&#62
      &#60li class="page-item"&#62&#60a href="#" class="page-link"&#62 10 &#60/a&#62&#60/li&#62
      &#60li class="page-item"&#62&#60a href="#" class="page-link"&#62 다음 &#60/a&#62&#60/li&#62
  &#60/ul&#62
&#60/nav&#62</code></pre>
![form](https://github.com/hi-choi/web3set/blob/master/wikiImg/img9_26comp.PNG)

---------------------------
Code
----
The code was written based on bootstrap 4.6 <br>
html : [26comp.html](https://github.com/hi-choi/web3set/blob/master/26comp.html)

Note
----
For more information, please refer to the [Bootstrap website.](https://getbootstrap.com/) <br>

[Previous Document](https://github.com/hi-choi/web3set/wiki)