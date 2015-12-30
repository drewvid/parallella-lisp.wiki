<p align="justify"><img style="float: left; margin: 0 12px 0 0; display: inline;" src="https://upload.wikimedia.org/wikipedia/commons/thumb/4/49/John_McCarthy_Stanford.jpg/800px-John_McCarthy_Stanford.jpg" alt="" width="209" height="139" align="left" /></p>
<p align="justify"><a href="http://en.wikipedia.org/wiki/Lisp_%28programming_language%29">LISP</a> has a long distinguished history and is the second oldest <a href="http://en.wikipedia.org/wiki/High-level_programming_language">high level programming language</a> in use today. My interest in this language led me to create a version for the Parellella board. The starting point was a <a href="https://parallella.org/forums/viewtopic.php?f=25&amp;t=66">blog post</a> on the parallella forum discussing how much LISP could fit on the board. In trying to answer this question for myself, I came across numerous references to John McCarthy’s paper, "<a href="https://docs.google.com/fileview?id=0B0ZnV_0C-Q7IOTRkNzVjZjMtMWE1NC00YzQ3LTgzMWEtM2UwY2I1YzdmNmM5&amp;hl=en">A Micro-Manual for Lisp - not the whole Truth</a>" and therefore stsrted there. The result is a small implementation of lisp which is void of any <a href="http://en.wikipedia.org/wiki/Garbage_collection_%28computer_science%29">garbage collection</a> but does run on the Parallella 16  board.</p>
<p align="justify">So how many primitives does one need to implement a turing complete version of LISP. Well, according to Johm McCathy’s original paper just 10:</p>

<ol>
	<li>
<div align="justify">(quote expr) - expr</div></li>
	<li>
<div align="justify">(car l) - the head of the list - (car (quote (1 2 3))) = 1</em></div></li>
	<li>
<div align="justify">(cdr l) - the tail of the list - (cdr (quote (1 2 3))) = (2 3)</div></li>
	<li>
<div align="justify">(cons expr1 expr2) - cons constructs lists and is the inverse of car and cdr - (cons (quote a) (quote (b c))) = (a b c)</div></li>
	<li>
<div align="justify">(equal symbol1 symbol2) - T if symbol1 = symbol2 - (equal (car (quote (a b))) (quote a)) = true (t)</div></li>
	<li>
<div align="justify">(atom expr) - T if expr is a symbol (atom)</div></li>
	<li>
<div align="justify">(cond (predicate_1 expr_1) ... (predicate_n expr_n)) = value expr_i when predicate_i is true - (cond ((atom (quote a)) (quote b)) ((quote t) (quote c))) = b.</div></li>
	<li>
<div align="justify">(label x 1) - 1 is assigned to x</div></li>
	<li>
<div align="justify">(label ff (lambda (x y) (cons (car x) y))) - defines the function ff - (ff '(a b) (cdr '(c d))) = (a d)</div></li>
	<li>
<div align="justify">(eval expr env) - Evaluate expression withing the current env</div></li>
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
