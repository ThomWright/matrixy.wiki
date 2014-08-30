<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [Module: arrays](#module-arrays)
  - [
arrays
](#arrays)
      - [<private, inner> combine](#private-inner-combine)
    - [Members](#members)
      - [<static> add(a1, a2) → {Array.<Array.<Number>>}](#static-adda1-a2-→-arrayarraynumber)
    - [Methods](#methods)
      - [<static> copy(arrays) → {Array.<Array.<Number>>}](#static-copyarrays-→-arrayarraynumber)
      - [<static> createBlank(numOfRows, numOfCols) → {Array.<Array.<Number>>}](#static-createblanknumofrows-numofcols-→-arrayarraynumber)
      - [<static> createIdentity(size) → {Array.<Array.<Number>>}](#static-createidentitysize-→-arrayarraynumber)
      - [<static> decompose(arrays) → {LUP}](#static-decomposearrays-→-lup)
      - [<static> getDimensions(arrays) → {Array.<Integer>}](#static-getdimensionsarrays-→-arrayinteger)
      - [<static> getNumOfColumns(arrays) → {Integer}](#static-getnumofcolumnsarrays-→-integer)
      - [<static> getNumOfRows(arrays) → {Integer}](#static-getnumofrowsarrays-→-integer)
      - [<static> getSize(arrays) → {String}](#static-getsizearrays-→-string)
      - [<static> invert(arrays) → {Array.<Array.<Number>>}](#static-invertarrays-→-arrayarraynumber)
      - [<static> isEmpty(arrays) → {Boolean}](#static-isemptyarrays-→-boolean)
      - [<static> isLowerTriangular(arrays) → {Boolean}](#static-islowertriangulararrays-→-boolean)
      - [<static> isSquare(arrays) → {Boolean}](#static-issquarearrays-→-boolean)
      - [<static> isUpperTriangular(arrays) → {Boolean}](#static-isuppertriangulararrays-→-boolean)
      - [<static> multiply(a1, a2) → {Array.<Array.<Number>>}](#static-multiplya1-a2-→-arrayarraynumber)
      - [<static> solve(A, b) → {Array.<Array.<Number>>}](#static-solvea-b-→-arrayarraynumber)
      - [<static> subtract(a1, a2) → {Array.<Array.<Number>>}](#static-subtracta1-a2-→-arrayarraynumber)
      - [<static> transpose(arrays) → {Array.<Array.<Number>>}](#static-transposearrays-→-arrayarraynumber)
      - [<private, inner> combine(a1, a2, f) → {Array.<Array.<Number>>}](#private-inner-combinea1-a2-f-→-arrayarraynumber)
      - [<private, inner> solve(lup, b) → {Array.<Array.<Number>>}](#private-inner-solvelup-b-→-arrayarraynumber)
    - [Type Definitions](#type-definitions)
      - [LUP](#lup)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Module: arrays</h1>
<section>
<header>
<h2>
arrays
</h2>
</header>
<article>
<div class="container-overview">
<div class="description"><p>API for dealing with matrices as simple 2D arrays.</p></div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L3">lineno 3</a>
</li>
</ul></dd>
</dl>
</div>
<h3 class="subsection-title">Members</h3>
<dl>
<dt>
<h4 class="name" id="combine"><span class="type-signature">&lt;private, inner> </span>combine<span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Internal reference to module.exports.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L12">lineno 12</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="add"><span class="type-signature">&lt;static> </span>add<span class="signature">(a1, a2)</span><span class="type-signature"> &rarr; {Array.&lt;Array.&lt;Number>>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Add two 2D arrays and return the result.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>a1</code></td>
<td class="type">
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>a2</code></td>
<td class="type">
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L274">lineno 274</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="copy"><span class="type-signature">&lt;static> </span>copy<span class="signature">(arrays)</span><span class="type-signature"> &rarr; {Array.&lt;Array.&lt;Number>>}</span></h4>
</dt>
<dd>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>arrays</code></td>
<td class="type">
<span class="param-type">!Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"><p>2D array to copy.</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L80">lineno 80</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="createBlank"><span class="type-signature">&lt;static> </span>createBlank<span class="signature">(numOfRows, <span class="optional">numOfCols</span>)</span><span class="type-signature"> &rarr; {Array.&lt;Array.&lt;Number>>}</span></h4>
</dt>
<dd>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Argument</th>
<th>Default</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>numOfRows</code></td>
<td class="type">
<span class="param-type">Integer</span>
</td>
<td class="attributes">
</td>
<td class="default">
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>numOfCols</code></td>
<td class="type">
<span class="param-type">Integer</span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="default">
numOfRows
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L50">lineno 50</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The blank (zeros) 2D array of given size.</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="createIdentity"><span class="type-signature">&lt;static> </span>createIdentity<span class="signature">(size)</span><span class="type-signature"> &rarr; {Array.&lt;Array.&lt;Number>>}</span></h4>
</dt>
<dd>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>size</code></td>
<td class="type">
<span class="param-type">Integer</span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L22">lineno 22</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>The identity 2D array of given size.</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="decompose"><span class="type-signature">&lt;static> </span>decompose<span class="signature">(arrays)</span><span class="type-signature"> &rarr; {LUP}</span></h4>
</dt>
<dd>
<div class="description">
<p>Decompose this 2D array into lower and upper triangular 2D arrays.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>arrays</code></td>
<td class="type">
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L334">lineno 334</a>
</li>
</ul></dd>
</dl>
<h5>Throws:</h5>
<div class="param-desc">
<span class="param-type">SingularMatrixException</span>
</div>
<h5>Returns:</h5>
<div class="param-desc">
<p>Lower and upper triangular 2D arrays, and a permutation 2D array.</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">LUP</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getDimensions"><span class="type-signature">&lt;static> </span>getDimensions<span class="signature">(arrays)</span><span class="type-signature"> &rarr; {Array.&lt;Integer>}</span></h4>
</dt>
<dd>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>arrays</code></td>
<td class="type">
<span class="param-type">!Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L162">lineno 162</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>e.g. [2, 3] for a 2x3 matrix</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Array.&lt;Integer></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getNumOfColumns"><span class="type-signature">&lt;static> </span>getNumOfColumns<span class="signature">(arrays)</span><span class="type-signature"> &rarr; {Integer}</span></h4>
</dt>
<dd>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>arrays</code></td>
<td class="type">
<span class="param-type">!Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L134">lineno 134</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Integer</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getNumOfRows"><span class="type-signature">&lt;static> </span>getNumOfRows<span class="signature">(arrays)</span><span class="type-signature"> &rarr; {Integer}</span></h4>
</dt>
<dd>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>arrays</code></td>
<td class="type">
<span class="param-type">!Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L148">lineno 148</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Integer</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getSize"><span class="type-signature">&lt;static> </span>getSize<span class="signature">(arrays)</span><span class="type-signature"> &rarr; {String}</span></h4>
</dt>
<dd>
<div class="description">
<p>Get a string representation of the 2D array size.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>arrays</code></td>
<td class="type">
<span class="param-type">!Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L173">lineno 173</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">String</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="invert"><span class="type-signature">&lt;static> </span>invert<span class="signature">(arrays)</span><span class="type-signature"> &rarr; {Array.&lt;Array.&lt;Number>>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Return an inverted version of the given 2D array.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>arrays</code></td>
<td class="type">
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L482">lineno 482</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="isEmpty"><span class="type-signature">&lt;static> </span>isEmpty<span class="signature">(arrays)</span><span class="type-signature"> &rarr; {Boolean}</span></h4>
</dt>
<dd>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>arrays</code></td>
<td class="type">
<span class="param-type">!Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L106">lineno 106</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Boolean</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="isLowerTriangular"><span class="type-signature">&lt;static> </span>isLowerTriangular<span class="signature">(arrays)</span><span class="type-signature"> &rarr; {Boolean}</span></h4>
</dt>
<dd>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>arrays</code></td>
<td class="type">
<span class="param-type">!Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L185">lineno 185</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Boolean</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="isSquare"><span class="type-signature">&lt;static> </span>isSquare<span class="signature">(arrays)</span><span class="type-signature"> &rarr; {Boolean}</span></h4>
</dt>
<dd>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>arrays</code></td>
<td class="type">
<span class="param-type">!Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L120">lineno 120</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Boolean</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="isUpperTriangular"><span class="type-signature">&lt;static> </span>isUpperTriangular<span class="signature">(arrays)</span><span class="type-signature"> &rarr; {Boolean}</span></h4>
</dt>
<dd>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>arrays</code></td>
<td class="type">
<span class="param-type">!Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L210">lineno 210</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Boolean</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="multiply"><span class="type-signature">&lt;static> </span>multiply<span class="signature">(a1, a2)</span><span class="type-signature"> &rarr; {Array.&lt;Array.&lt;Number>>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Multiple two 2D arrays and return the result.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>a1</code></td>
<td class="type">
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>a2</code></td>
<td class="type">
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L302">lineno 302</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="solve"><span class="type-signature">&lt;static> </span>solve<span class="signature">(A, b)</span><span class="type-signature"> &rarr; {Array.&lt;Array.&lt;Number>>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Solve the matrix equation Ax = b for x with matrix size N.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>A</code></td>
<td class="type">
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"><p>NxN</p></td>
</tr>
<tr>
<td class="name"><code>b</code></td>
<td class="type">
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"><p>Nx1</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L404">lineno 404</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Nx1</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="subtract"><span class="type-signature">&lt;static> </span>subtract<span class="signature">(a1, a2)</span><span class="type-signature"> &rarr; {Array.&lt;Array.&lt;Number>>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Subtract a2 from a1 and return the result.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>a1</code></td>
<td class="type">
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>a2</code></td>
<td class="type">
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L288">lineno 288</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="transpose"><span class="type-signature">&lt;static> </span>transpose<span class="signature">(arrays)</span><span class="type-signature"> &rarr; {Array.&lt;Array.&lt;Number>>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Return a transposed version of the given 2D array.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>arrays</code></td>
<td class="type">
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L457">lineno 457</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="combine"><span class="type-signature">&lt;private, inner> </span>combine<span class="signature">(a1, a2, f)</span><span class="type-signature"> &rarr; {Array.&lt;Array.&lt;Number>>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Create a new 2D array from a combination of two.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>a1</code></td>
<td class="type">
<span class="param-type">!Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>a2</code></td>
<td class="type">
<span class="param-type">!Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>f</code></td>
<td class="type">
<span class="param-type"><a href="global.html#Number-Number--Number">Number-Number--Number</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L248">lineno 248</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="solve"><span class="type-signature">&lt;private, inner> </span>solve<span class="signature">(lup, b)</span><span class="type-signature"> &rarr; {Array.&lt;Array.&lt;Number>>}</span></h4>
</dt>
<dd>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>lup</code></td>
<td class="type">
<span class="param-type">LUP</span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>b</code></td>
<td class="type">
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L422">lineno 422</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</dd>
</dl>
</dd>
</dl>
<h3 class="subsection-title">Type Definitions</h3>
<dl>
<dt>
<h4 class="name" id="LUP">LUP</h4>
</dt>
<dd>
<h5>Type:</h5>
<ul>
<li>
<span class="param-type">object</span>
</li>
</ul>
<dl class="details">
<h5 class="subsection-title">Properties:</h5>
<dl>
<table class="props">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>l</code></td>
<td class="type">
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"><p>Lower triangular matrix.</p></td>
</tr>
<tr>
<td class="name"><code>u</code></td>
<td class="type">
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"><p>Upper triangular matrix.</p></td>
</tr>
<tr>
<td class="name"><code>p</code></td>
<td class="type">
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
</td>
<td class="description last"><p>Permutation matrix.</p></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L318">lineno 318</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>