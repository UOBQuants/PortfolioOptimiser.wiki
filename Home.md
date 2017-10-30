<h1> Welcome to The UoB Quants Specific Coding Standards (SCS)! </h1>

<h2> Comments are essential! </h2>
Each script/function must contain this kind of comments:
<ul> 
 <li> Purpose of the script/function (at the top) </li>
 <li> Explanation of what the next few lines are used to (before every chunk of code that have a specific aim)
   <blockquote> <i>example</i>: 
    <br> <pre> %% Generate the sample of X and compute the transformed sample of Y 
 j_ = 10000; % number of simulations 
 m = [0.17; 0.06]; 
 s2 = [0.06, -0.03; -0.03, 0.02]; </pre>  </blockquote> </li>
 <li> Explanation of what specific lines compute
  <blockquote> <i>example</i>:
 <br> <pre> j_ = 10000; % number of simulations </pre>  </blockquote> </li>
 <li> If your function needs instructions to be used add a [function name]_README file. </li>
</ul>

<h2> Indentation Sytle </h2>
Basically, curly brackets (where needed) must be in a new line and everything inside should be indented
<blockquote> <i>example</i>:
<br> <pre>while (x == y)
{     
    something();    
    somethingelse();
    if (some_error)
        do_correct();
    else
        continue_as_usual();
} </pre>  </blockquote> 

<h2> For more look at the <a href="http://ex.persici.co.uk/coding-standards"> General Coding Standards </a> <h2>