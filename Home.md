<p align="justify"><img style="float: left; margin: 0 12px 0 0; display: inline;" src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/49/John_McCarthy_Stanford.jpg/800px-John_McCarthy_Stanford.jpg" alt="" width="209" height="139" align="left" /></p>
<p align="justify"><a href="http://en.wikipedia.org/wiki/Lisp_%28programming_language%29">LISP</a> has a long distinguished history and is the second oldest <a href="http://en.wikipedia.org/wiki/High-level_programming_language">high level programming language</a> in use today. My interest in this language led me to create a version for the Parellella board. The starting point was a <a href="https://parallella.org/forums/viewtopic.php?f=25&amp;t=66">blog post</a> on the parallella forum discussing how much LISP could fit on the board. In trying to answer this question for myself, I came across numerous references to John McCarthy’s paper, "<a href="https://docs.google.com/fileview?id=0B0ZnV_0C-Q7IOTRkNzVjZjMtMWE1NC00YzQ3LTgzMWEtM2UwY2I1YzdmNmM5&amp;hl=en">A Micro-Manual for Lisp - not the whole Truth</a>" and therefore stsrted there. The result is a small implementation of lisp which is void of any <a href="http://en.wikipedia.org/wiki/Garbage_collection_%28computer_science%29">garbage collection</a> but does run on the Parallella 16  board.</p>
<p align="justify">So how many primitives does one need to implement a turing complete version of LISP. Well, according to Johm McCathy’s original paper just 10:</p>

<ol>
	<li>
<div align="justify">value (QUOTE e) = e;</div></li>
	<li>
<div align="justify">value (CAR e) = the first element of value e. Thus value (CAR (QUOTE (A B C))) = A. <em>Where e is a non-empty list;</em></div></li>
	<li>
<div align="justify">value (CDR e) = the list that remains when the first element of value e is deleted. Thus value (CDR (QUOTE (A B C))) = (B C). <em>Where e is a non-empty list;</em></div></li>
	<li>
<div align="justify">value (CONS el e2) = the list that results from prefixing value el onto the list value e2. Thus value (CONS (QUOTE A) (QUOTE (B C))) = (A B C);</div></li>
	<li>
<div align="justify">value (EQUAL e1 e2) is T if value e1 = value e2. Otherwise, its value is NIL. Thus value (EQUAL (CAR (QUOTE (A B))) (QUOTE A)) = T;</div></li>
	<li>
<div align="justify">value (ATOM e) = T if value e is an atom; otherwise its value is NIL;</div></li>
	<li>
<div align="justify">value (COND(p1 e1) ... (pn en)) = value ei, where pi is the the first of the p's whose value is not NIL. Thus value (COND ((ATOM (QUOTE A)) (QUOTE B)) ((QUOTE T) (QUOTE C))) = B.</div></li>
	<li>
<div align="justify">An atom v, regarded as a variable, may have a value.</div></li>
	<li>
<div align="justify">value ((LAMBDA (v1 ... vn) e) e1 ... en) is the same as value e but in an environment in which the variables v1 ... vn take the values of the expressions e1 ... en in the original environment.</div></li>
	<li>
<div align="justify">The above rules for evaluating LISP expressions can themselves be expressed as a LISP function (EVAL e a), where e is an expression to be evaluated, and a is a list of variable-value pairs</div></li>
</ol>
<p align="justify">The aditoinal primitives added by me are:</p>

<ol>
	<li>
<div align="justify">nilp</div></li>
	<li>
<div align="justify">append</div></li>
	<li>
<div align="justify">concat</div></li>
	<li>
<div align="justify">loop</div></li>
	<li>
<div align="justify">block</div></li>
	<li>
<div align="justify">progn</div></li>
	<li>
<div align="justify">if</div></li>
	<li>
<div align="justify">define</div></li>
	<li>
<div align="justify">ldefine</div></li>
	<li>
<div align="justify">print</div></li>
	<li>
<div align="justify">terpri</div></li>
	<li>
<div align="justify">&lt;</div></li>
	<li>
<div align="justify">&gt;</div></li>
	<li>
<div align="justify">+</div></li>
	<li>
<div align="justify">-</div></li>
	<li>
<div align="justify">/</div></li>
	<li>
<div align="justify">*</div></li>
	<li>
<div align="justify">=</div></li>
</ol>
<p align="justify">The difference is accounted for by the extra functions for printing, looping, block processing, list processing and integer arithmetic.</p>
<p align="justify">The code isn’t documented because I intend to do that with a series of blog posts over the next few months or so. This being the first.</p>
<p align="justify">The code is hosted on github. There you can find two versions of LISP - a version for the Parallella board with no garbage collection and one with rudimentary garbage collection which compiles and runs on a standard computer.</p>

<h1>The implementation</h1>
<p align="justify">The most important part of a LISP implementation is the function EVAL. While this is the case Idid in fact start by implementing the READ and PRINT functions first after deciding on  am appropriate data structure for linked lists.</p>
