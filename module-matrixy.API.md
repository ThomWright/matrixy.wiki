<!-- START doctoc generated TOC please keep comment here to allow auto update -->
<!-- DON'T EDIT THIS SECTION, INSTEAD RE-RUN doctoc TO UPDATE -->
**Table of Contents**  *generated with [DocToc](http://doctoc.herokuapp.com/)*

- [Module: matrixy](#module-matrixy)
  - [
matrixy
](#matrixy)
    - [Namespaces](#namespaces)
    - [Members](#members)
      - [<private, inner> t](#private-inner-t)
    - [Methods](#methods)
      - [<static> copy(matrix) → {module:matrixy.Matrix}](#static-copymatrix-→-modulematrixymatrix)
      - [<static> createBlankMatrix(size) → {module:matrixy.Matrix}](#static-createblankmatrixsize-→-modulematrixymatrix)
      - [<static> createIdentityMatrix(size) → {module:matrixy.Matrix}](#static-createidentitymatrixsize-→-modulematrixymatrix)
      - [<static> createImmutableMatrix(arrays) → {module:matrixy.Matrix}](#static-createimmutablematrixarrays-→-modulematrixymatrix)
      - [<static> createMatrix(arrays) → {module:matrixy.Matrix}](#static-creatematrixarrays-→-modulematrixymatrix)
      - [<static> decompose(matrix) → {LUP}](#static-decomposematrix-→-lup)
      - [<static> get(row, col) → {Number}](#static-getrow-col-→-number)
      - [<static> getDimensionsOf(matrix) → {Array.<Integer>}](#static-getdimensionsofmatrix-→-arrayinteger)
      - [<static> innerArraysOf(matrix) → {Array.<Array.<Number>>}](#static-innerarraysofmatrix-→-arrayarraynumber)
      - [<static> invert(matrix) → {module:matrixy.Matrix}](#static-invertmatrix-→-modulematrixymatrix)
      - [<static> isLowerTriangular(matrix) → {Boolean}](#static-islowertriangularmatrix-→-boolean)
      - [<static> isUpperTriangular(matrix) → {Boolean}](#static-isuppertriangularmatrix-→-boolean)
      - [<static> minus(matrix) → {module:matrixy.MatrixOperation}](#static-minusmatrix-→-modulematrixymatrixoperation)
      - [<static> numOfColsOf(matrix) → {Number}](#static-numofcolsofmatrix-→-number)
      - [<static> numOfRowsOf(matrix) → {Number}](#static-numofrowsofmatrix-→-number)
      - [<static> plus(matrix) → {module:matrixy.MatrixOperation}](#static-plusmatrix-→-modulematrixymatrixoperation)
      - [<static> set(row, col) → {module:matrixy~setter}](#static-setrow-col-→-modulematrixy~setter)
      - [<static> sizeOf(matrix) → {String}](#static-sizeofmatrix-→-string)
      - [<static> solve(A, b) → {module:matrixy.Matrix}](#static-solvea-b-→-modulematrixymatrix)
      - [<static> times(matrix) → {module:matrixy.MatrixOperation}](#static-timesmatrix-→-modulematrixymatrixoperation)
      - [<static> transpose(matrix) → {module:matrixy.Matrix}](#static-transposematrix-→-modulematrixymatrix)
      - [<private, inner> checkCanMultiply(a1, a2)](#private-inner-checkcanmultiplya1-a2)
      - [<private, inner> checkSizesMatch(a1, a2)](#private-inner-checksizesmatcha1-a2)
    - [Type Definitions](#type-definitions)
      - [LUP](#lup)
      - [Matrix(op) → {Array.<Array.<Number>>|*}](#matrixop-→-arrayarraynumber|)
      - [MatrixOperation(matrix) → {*}](#matrixoperationmatrix-→-)

<!-- END doctoc generated TOC please keep comment here to allow auto update -->

<!-- GENERATED WITH WICKED. Don't edit this file directly, instead run wicked again to regenerate API docs -->
<div class="jsdoc-githubify">
<h1 class="page-title">Module: matrixy</h1>
<section>
<header>
<h2>
matrixy
</h2>
</header>
<article>
<div class="container-overview">
<div class="description"><p>API for dealing with matrices as wrapped functions.</p></div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L3">lineno 3</a>
</li>
</ul></dd>
</dl>
</div>
<h3 class="subsection-title">Namespaces</h3>
<dl>
<dt><a href="namespaces.html#module:matrixy~setter"><a href="module-matrixy-setter.html">setter</a></a></dt>
<dd></dd>
</dl>
<h3 class="subsection-title">Members</h3>
<dl>
<dt>
<h4 class="name" id="t"><span class="type-signature">&lt;private, inner> </span>t<span class="type-signature"></span></h4>
</dt>
<dd>
<div class="description">
<p>Internal reference to module.exports.</p>
</div>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L21">lineno 21</a>
</li>
</ul></dd>
</dl>
</dd>
</dl>
<h3 class="subsection-title">Methods</h3>
<dl>
<dt>
<h4 class="name" id="copy"><span class="type-signature">&lt;static> </span>copy<span class="signature">(matrix)</span><span class="type-signature"> &rarr; {<a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Return a copy of the given Matrix.</p>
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
<td class="name"><code>matrix</code></td>
<td class="type">
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L111">lineno 111</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="createBlankMatrix"><span class="type-signature">&lt;static> </span>createBlankMatrix<span class="signature">(size)</span><span class="type-signature"> &rarr; {<a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Create a blank <a href="module-matrixy.html#Matrix"><code>module:matrixy.Matrix</code></a> of the given size.</p>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L102">lineno 102</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="createIdentityMatrix"><span class="type-signature">&lt;static> </span>createIdentityMatrix<span class="signature">(size)</span><span class="type-signature"> &rarr; {<a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Create an identity <a href="module-matrixy.html#Matrix"><code>module:matrixy.Matrix</code></a> of the given size.</p>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L92">lineno 92</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="createImmutableMatrix"><span class="type-signature">&lt;static> </span>createImmutableMatrix<span class="signature">(arrays)</span><span class="type-signature"> &rarr; {<a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Create an immutable <a href="module-matrixy.html#Matrix"><code>module:matrixy.Matrix</code></a> from a 2D array.
All <a href="module-matrixy.html#MatrixOperation"><code>module:matrixy.MatrixOperation</code></a>s will be performed on a copy of the 2D array.</p>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L77">lineno 77</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="createMatrix"><span class="type-signature">&lt;static> </span>createMatrix<span class="signature">(arrays)</span><span class="type-signature"> &rarr; {<a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Create a <a href="module-matrixy.html#Matrix"><code>module:matrixy.Matrix</code></a> from a 2D array.</p>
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
<td class="description last"><p>2D array</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L55">lineno 55</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="decompose"><span class="type-signature">&lt;static> </span>decompose<span class="signature">(matrix)</span><span class="type-signature"> &rarr; {LUP}</span></h4>
</dt>
<dd>
<div class="description">
<p>Decompose this matrix into an LU pair.</p>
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
<td class="name"><code>matrix</code></td>
<td class="type">
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L343">lineno 343</a>
</li>
</ul></dd>
<dt class="tag-see">See:</dt>
<dd class="tag-see">
<ul>
<li><a href="module-arrays.html#decompose"><code>module:arrays.decompose</code></a></li>
</ul>
</dd>
</dl>
<h5>Returns:</h5>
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
<h4 class="name" id="get"><span class="type-signature">&lt;static> </span>get<span class="signature">(row, col)</span><span class="type-signature"> &rarr; {Number}</span></h4>
</dt>
<dd>
<div class="description">
<p>Get an entry in the matrix at position (row, col).</p>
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
<td class="name"><code>row</code></td>
<td class="type">
<span class="param-type">Integer</span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>col</code></td>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L123">lineno 123</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Number</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="getDimensionsOf"><span class="type-signature">&lt;static> </span>getDimensionsOf<span class="signature">(matrix)</span><span class="type-signature"> &rarr; {Array.&lt;Integer>}</span></h4>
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
<td class="name"><code>matrix</code></td>
<td class="type">
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L198">lineno 198</a>
</li>
</ul></dd>
<dt class="tag-see">See:</dt>
<dd class="tag-see">
<ul>
<li><a href="module-arrays.html#getDimensions"><code>module:arrays.getDimensions</code></a></li>
</ul>
</dd>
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
<h4 class="name" id="innerArraysOf"><span class="type-signature">&lt;static> </span>innerArraysOf<span class="signature">(matrix)</span><span class="type-signature"> &rarr; {Array.&lt;Array.&lt;Number>>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Get the wrapped 2D arrays of a <a href="module-matrixy.html#Matrix"><code>module:matrixy.Matrix</code></a></p>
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
<td class="name"><code>matrix</code></td>
<td class="type">
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L238">lineno 238</a>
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
<h4 class="name" id="invert"><span class="type-signature">&lt;static> </span>invert<span class="signature">(matrix)</span><span class="type-signature"> &rarr; {<a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Return an inverted version of the given <a href="module-matrixy.html#Matrix"><code>module:matrixy.Matrix</code></a>.</p>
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
<td class="name"><code>matrix</code></td>
<td class="type">
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L375">lineno 375</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Inverted matrix.</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="isLowerTriangular"><span class="type-signature">&lt;static> </span>isLowerTriangular<span class="signature">(matrix)</span><span class="type-signature"> &rarr; {Boolean}</span></h4>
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
<td class="name"><code>matrix</code></td>
<td class="type">
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L218">lineno 218</a>
</li>
</ul></dd>
<dt class="tag-see">See:</dt>
<dd class="tag-see">
<ul>
<li><a href="module-arrays.html#isLowerTriangular"><code>module:arrays.isLowerTriangular</code></a></li>
</ul>
</dd>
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
<h4 class="name" id="isUpperTriangular"><span class="type-signature">&lt;static> </span>isUpperTriangular<span class="signature">(matrix)</span><span class="type-signature"> &rarr; {Boolean}</span></h4>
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
<td class="name"><code>matrix</code></td>
<td class="type">
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L228">lineno 228</a>
</li>
</ul></dd>
<dt class="tag-see">See:</dt>
<dd class="tag-see">
<ul>
<li><a href="module-arrays.html#isUpperTriangular"><code>module:arrays.isUpperTriangular</code></a></li>
</ul>
</dd>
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
<h4 class="name" id="minus"><span class="type-signature">&lt;static> </span>minus<span class="signature">(matrix)</span><span class="type-signature"> &rarr; {<a href="module-matrixy.html#MatrixOperation">module:matrixy.MatrixOperation</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Infix function to subtract a Matrix from another</p>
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
<td class="name"><code>matrix</code></td>
<td class="type">
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L304">lineno 304</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="module-matrixy.html#MatrixOperation">module:matrixy.MatrixOperation</a></span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>c = a(minus(b)); // JavaScript
c = a minus b # CoffeeScript</code></pre>
</dd>
<dt>
<h4 class="name" id="numOfColsOf"><span class="type-signature">&lt;static> </span>numOfColsOf<span class="signature">(matrix)</span><span class="type-signature"> &rarr; {Number}</span></h4>
</dt>
<dd>
<div class="description">
<p>Get the number of columns in the given matrix.</p>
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
<td class="name"><code>matrix</code></td>
<td class="type">
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L188">lineno 188</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Number</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="numOfRowsOf"><span class="type-signature">&lt;static> </span>numOfRowsOf<span class="signature">(matrix)</span><span class="type-signature"> &rarr; {Number}</span></h4>
</dt>
<dd>
<div class="description">
<p>Get the number of rows in the given matrix.</p>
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
<td class="name"><code>matrix</code></td>
<td class="type">
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L178">lineno 178</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Number</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="plus"><span class="type-signature">&lt;static> </span>plus<span class="signature">(matrix)</span><span class="type-signature"> &rarr; {<a href="module-matrixy.html#MatrixOperation">module:matrixy.MatrixOperation</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Infix function to add two Matrices.</p>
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
<td class="name"><code>matrix</code></td>
<td class="type">
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L288">lineno 288</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="module-matrixy.html#MatrixOperation">module:matrixy.MatrixOperation</a></span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>c = a(plus(b)); // JavaScript
c = a plus b # CoffeeScript</code></pre>
</dd>
<dt>
<h4 class="name" id="set"><span class="type-signature">&lt;static> </span>set<span class="signature">(row, col)</span><span class="type-signature"> &rarr; {<a href="module-matrixy-setter.html">module:matrixy~setter</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Set an entry in the matrix to a given value.</p>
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
<td class="name"><code>row</code></td>
<td class="type">
<span class="param-type">Integer</span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>col</code></td>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L137">lineno 137</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="module-matrixy-setter.html">module:matrixy~setter</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="sizeOf"><span class="type-signature">&lt;static> </span>sizeOf<span class="signature">(matrix)</span><span class="type-signature"> &rarr; {String}</span></h4>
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
<td class="name"><code>matrix</code></td>
<td class="type">
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L208">lineno 208</a>
</li>
</ul></dd>
<dt class="tag-see">See:</dt>
<dd class="tag-see">
<ul>
<li><a href="module-arrays.html#getSize"><code>module:arrays.getSize</code></a></li>
</ul>
</dd>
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
<h4 class="name" id="solve"><span class="type-signature">&lt;static> </span>solve<span class="signature">(A, b)</span><span class="type-signature"> &rarr; {<a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a>}</span></h4>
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
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</td>
<td class="description last"><p>NxN</p></td>
</tr>
<tr>
<td class="name"><code>b</code></td>
<td class="type">
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</td>
<td class="description last"><p>Nx1</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L355">lineno 355</a>
</li>
</ul></dd>
<dt class="tag-see">See:</dt>
<dd class="tag-see">
<ul>
<li><a href="module-arrays.html#solve"><code>module:arrays.solve</code></a></li>
</ul>
</dd>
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
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="times"><span class="type-signature">&lt;static> </span>times<span class="signature">(matrix)</span><span class="type-signature"> &rarr; {<a href="module-matrixy.html#MatrixOperation">module:matrixy.MatrixOperation</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Infix function to multiply two Matrices.</p>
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
<td class="name"><code>matrix</code></td>
<td class="type">
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L320">lineno 320</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="module-matrixy.html#MatrixOperation">module:matrixy.MatrixOperation</a></span>
</dd>
</dl>
<h5>Example</h5>
<pre class="prettyprint"><code>c = a(times(b)); // JavaScript
c = a times b # CoffeeScript</code></pre>
</dd>
<dt>
<h4 class="name" id="transpose"><span class="type-signature">&lt;static> </span>transpose<span class="signature">(matrix)</span><span class="type-signature"> &rarr; {<a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Return a transposed version of the given <a href="module-matrixy.html#Matrix"><code>module:matrixy.Matrix</code></a>.</p>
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
<td class="name"><code>matrix</code></td>
<td class="type">
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L365">lineno 365</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Transposed matrix.</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="checkCanMultiply"><span class="type-signature">&lt;private, inner> </span>checkCanMultiply<span class="signature">(a1, a2)</span><span class="type-signature"></span></h4>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L263">lineno 263</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="checkSizesMatch"><span class="type-signature">&lt;private, inner> </span>checkSizesMatch<span class="signature">(a1, a2)</span><span class="type-signature"></span></h4>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L249">lineno 249</a>
</li>
</ul></dd>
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
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</td>
<td class="description last"><p>Lower triangular matrix.</p></td>
</tr>
<tr>
<td class="name"><code>u</code></td>
<td class="type">
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</td>
<td class="description last"><p>Upper triangular matrix.</p></td>
</tr>
<tr>
<td class="name"><code>p</code></td>
<td class="type">
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</td>
<td class="description last"><p>Permutation matrix.</p></td>
</tr>
</tbody>
</table></dl>
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L326">lineno 326</a>
</li>
</ul></dd>
</dl>
</dd>
<dt>
<h4 class="name" id="Matrix"><span class="type-signature"></span>Matrix<span class="signature">(<span class="optional">op</span>)</span><span class="type-signature"> &rarr; {Array.&lt;Array.&lt;Number>>|*}</span></h4>
</dt>
<dd>
<div class="description">
<p>A Matrix. Can be given a <a href="module-matrixy.html#MatrixOperation"><code>module:matrixy.MatrixOperation</code></a>.</p>
</div>
<h5>Parameters:</h5>
<table class="params">
<thead>
<tr>
<th>Name</th>
<th>Type</th>
<th>Argument</th>
<th class="last">Description</th>
</tr>
</thead>
<tbody>
<tr>
<td class="name"><code>op</code></td>
<td class="type">
<span class="param-type"><a href="module-matrixy.html#MatrixOperation">module:matrixy.MatrixOperation</a></span>
</td>
<td class="attributes">
&lt;optional><br>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L33">lineno 33</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<div class="param-desc">
<p>Internal 2D array if no params given, else result of op.</p>
</div>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
|
<span class="param-type">*</span>
</dd>
</dl>
</dd>
<dt>
<h4 class="name" id="MatrixOperation"><span class="type-signature"></span>MatrixOperation<span class="signature">(matrix)</span><span class="type-signature"> &rarr; {*}</span></h4>
</dt>
<dd>
<div class="description">
<p>Operation on a <a href="module-matrixy.html#Matrix"><code>module:matrixy.Matrix</code></a>.</p>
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
<td class="name"><code>matrix</code></td>
<td class="type">
<span class="param-type"><a href="module-matrixy.html#Matrix">module:matrixy.Matrix</a></span>
</td>
<td class="description last"></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L41">lineno 41</a>
</li>
</ul></dd>
</dl>
<h5>Returns:</h5>
<dl>
<dt>
Type
</dt>
<dd>
<span class="param-type">*</span>
</dd>
</dl>
</dd>
</dl>
</article>
</section>
</div>
<br>
<h6><em>Generated with <a href="https://github.com/thlorenz/wicked">wicked</a>.</em></h6>