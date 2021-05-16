
Bootstrap Form
=======================
Document
---
### Base Form
* form-group, form-control
<pre><code>&#60form name="frm1" id="frm1" method="post"&#62
&#60div class="form-group"&#62
    &#60label for="userid"&#62아이디&#60/label&#62
    &#60input type="text" name="userid" id="userid" class="form-control col-5"&#62
&#60/div&#62
&#60div class="form-group"&#62
    &#60label for="passwd"&#62비밀번호&#60/label&#62
    &#60input type="password" name="passwd" id="passwd" class="form-control col-5"&#62
&#60/div&#62
&#60div class="form-group"&#62
    &#60button type="button" class="btn btn-primary"&#62로그인&#60/button&#62
&#60/div&#62
&#60/form&#62</code></pre>
![form](https://github.com/hi-choi/web3set/blob/master/wikiImg/img1_25form.PNG)

### Single line form
* row, col
<pre><code>&#60form name="frm1" id="frm1" method="post"&#62
&#60div class="form-group row"&#62
    &#60label for="userid class="col-2 offset-1"&#62아이디&#60/label&#62
    &#60input type="text" name="userid" id="userid" class="form-control col-5"&#62
&#60/div&#62
&#60div class="form-group row"&#62
    &#60label for="passwd class="col-2 offset-1"&#62비밀번호&#60/label&#62
    &#60input type="password" name="passwd" id="passwd" class="form-control col-5"&#62
&#60/div&#62
&#60div class="form-group row"&#62
    &#60div class="col-2 offset-1"&#62&#60/div&#62
    &#60button type="button" class="btn btn-primary"&#62로그인&#60/button&#62
&#60/div&#62
&#60/form&#62</code></pre>
![form](https://github.com/hi-choi/web3set/blob/master/wikiImg/img2_25form.PNG)

* form-inline
<pre><code>&#60form class="form-inline"&#62
  &#60div class="form-group mb-2"&#62
    &#60label for="staticEmail2" class="sr-only"&#62Email&#60/label&#62
    &#60input type="text" readonly class="form-control-plaintext" id="staticEmail2" value="email@example.com"&#62
  &#60/div&#62
  &#60div class="form-group mx-sm-3 mb-2"&#62
    &#60label for="inputPassword2" class="sr-only"&#62Password&#60/label&#62
    &#60input type="password" class="form-control" id="inputPassword2" placeholder="Password"&#62
  &#60/div&#62
    &#60button type="submit" class="btn btn-primary mb-2"&#62Confirm identity&#60/button&#62
&#60/form&#62</code></pre>
![form](https://github.com/hi-choi/web3set/blob/master/wikiImg/img3_25form.PNG)

### radio/checkbox button
* form-check, form-check-input, form-check-label
<pre><code>&#60form name="frm3" id="frm3"&#62
  &#60div class="form-check form-check-inline"&#62
    &#60input class="form-check-input" type="radio" name="gender" id="gender" value="1"&#62
    &#60label class="form-check-label"&#62남자&#60/label&#62
  &#60/div&#62
  &#60div class="form-check form-check-inline"&#62
    &#60input class="form-check-input" type="radio" name="gender" id="gender" value="2"&#62
    &#60label class="form-check-label"&#62여자&#60/label&#62
  &#60/div&#62</code></pre>
![form](https://github.com/hi-choi/web3set/blob/master/wikiImg/img4_25form.PNG)

<pre><code>&#60form name="frm4" id="frm4"&#62
  &#60div class="form-check form-check-inline"&#62
    &#60input class="form-check-input" type="checkbox" name="gender" id="gender" value="1"&#62
    &#60label class="form-check-label"&#62여행&#60/label&#62
  &#60/div&#62
  &#60div class="form-check form-check-inline"&#62
    &#60input class="form-check-input" type="checkbox" name="gender" id="gender" value="2"&#62
    &#60label class="form-check-label"&#62독서&#60/label&#62
  &#60/div&#62
  &#60div class="form-check form-check-inline"&#62
    &#60input class="form-check-input" type="checkbox" name="gender" id="gender" value="3"&#62
    &#60label class="form-check-label"&#62운동&#60/label&#62
  &#60/div&#62
&#60/form&#62</code></pre>
![form](https://github.com/hi-choi/web3set/blob/master/wikiImg/img5_25form.PNG)
---------------------------
Code
----
The code was written based on bootstrap 4.6 <br>
html : [25form.html](https://github.com/hi-choi/web3set/blob/master/25form.html)

Note
----
For more information, please refer to the [Bootstrap website.](https://getbootstrap.com/) <br>

[Previous Document](https://github.com/hi-choi/web3set/wiki)