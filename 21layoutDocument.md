
Bootstrap Layout
=======================
Document
---

* Layout System
  * Fixed Width vs Flow Width
  * Fixed Width : container
  * Flow Width : container-fluid
<pre>
<code>&#60div class="container bg box"&#62Fixed width&#60/div&#62
&#60hr&#62
&#60div class="container-fluid bg box"&#62Flow width&#60/div&#62 </code> 
</pre>
![layout](#)
 

* Grid System
  * Bootstrap uses a responsive 12-row grid system
  * container : Define the entire layout space
  * row : split row
  * col : split column
  * col-breakpoint : Determines the width of the column with the flow width if it is below the breakpoint, and with a fixed width if it is above the breakpoint.
<pre>
<code>&#60!-- Fixed Width --&#62
&#60div class="container bg box"&#62
   &#60div class="row"&#62
   &#60div class="box2 col-1"&#62 1 &#60/div&#62
   &#60div class="box2 col-1"&#62 2 &#60/div&#62
   &#60div class="box2 col-1"&#62 3 &#60/div&#62
   &#60div class="box2 col-1"&#62 4 &#60/div&#62
   &#60div class="box2 col-1"&#62 5 &#60/div&#62
   &#60div class="box2 col-1"&#62 6 &#60/div&#62
   &#60div class="box2 col-1"&#62 7 &#60/div&#62
   &#60div class="box2 col-1"&#62 8 &#60/div&#62
   &#60div class="box2 col-1"&#62 9 &#60/div&#62
   &#60div class="box2 col-1"&#62 10 &#60/div&#62
   &#60div class="box2 col-1"&#62 11 &#60/div&#62
   &#60div class="box2 col-1"&#62 12 &#60/div&#62
   &#60/div&#62      
&#60/div&#62    
&#60hr&#62
&#60!-- Flow Width --&#62
&#60div class="container-fluid bg box"&#62
   &#60div class="row"&#62
   &#60div class="box2 col-1"&#62 1 &#60/div&#62
   &#60div class="box2 col-1"&#62 2 &#60/div&#62
   &#60div class="box2 col-1"&#62 3 &#60/div&#62
   &#60div class="box2 col-1"&#62 4 &#60/div&#62
   &#60div class="box2 col-1"&#62 5 &#60/div&#62
   &#60div class="box2 col-1"&#62 6 &#60/div&#62
   &#60div class="box2 col-1"&#62 7 &#60/div&#62
   &#60div class="box2 col-1"&#62 8 &#60/div&#62
   &#60div class="box2 col-1"&#62 9 &#60/div&#62
   &#60div class="box2 col-1"&#62 10 &#60/div&#62
   &#60div class="box2 col-1"&#62 11 &#60/div&#62
   &#60div class="box2 col-1"&#62 12 &#60/div&#62
   &#60/div&#62      
&#60/div&#62</code> 
</pre>

<pre>
<code>&#60hr&#62&#60!-- Flowed Column width By Breakpoint --&#62
&#60div class="container bg box"&#62
   &#60div class="row"&#62
   &#60div class="box2 col-md"&#62 1 &#60/div&#62
   &#60div class="box2 col-md"&#62 2 &#60/div&#62
   &#60div class="box2 col-md"&#62 3 &#60/div&#62
   &#60/div&#62      
&#60/div&#62  
      
&#60hr&#62&#60!-- Fixed Column Width --&#62
&#60div class="container bg box"&#62
   &#60div class="row"&#62
   &#60div class="box2 col"&#62 1 &#60/div&#62
   &#60div class="box2 col"&#62 2 &#60/div&#62
   &#60div class="box2 col"&#62 3 &#60/div&#62
   &#60/div&#62      
&#60/div&#62</code> 
</pre>

<pre>
<code>&#60!-- Example --&#62
&#60div class="container"&#62
        &#60header class="row box2" style="background: yellow"&#62
            &#60div class="col-md"&#62header&#60/div&#62&#60/header&#62
        &#60nav class="row box2" style="background: lightblue"&#62
            &#60div class="col-md"&#62nav&#60/div&#62&#60/nav&#62
          
        &#60div id="main" class="row" style="height: 500px"&#62
            &#60aside class="col-md-3" style="background: lightgreen"&#62menu&#60/aside&#62
            &#60section class="col-md-9"
                     style="background: lightyellow"&#62main&#60/section&#62
        &#60/div&#62   
          
        &#60footer class="row box2" style="background: "&#62
            &#60div class="col-md"&#62footer&#60/div&#62&#60/footer&#62  
&#60/div&#62 </code> 
</pre>
![layout]()

---------------------------
Code
----
The code was written based on bootstrap 4.6 <br>
[21layoutV2.html](https://github.com/hi-choi/web3set/blob/master/21layoutV2.html)

Note
----
For more information, please refer to the [Bootstrap website.](https://getbootstrap.com/) <br>

[Previous Document](https://github.com/hi-choi/web3set/wiki)