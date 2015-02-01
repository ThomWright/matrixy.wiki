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
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L267">lineno 267</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L352">lineno 352</a>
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
<h4 class="name" id="determinant"><span class="type-signature">&lt;static> </span>determinant<span class="signature">(arrays)</span><span class="type-signature"> &rarr; {Number}</span></h4>
</dt>
<dd>
<div class="description">
<p>Return the determinant of the given 2D array.</p>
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
<td class="description last"><p>Square matrix</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js">arrays.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L553">lineno 553</a>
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
<h4 class="name" id="divide"><span class="type-signature">&lt;static> </span>divide<span class="signature">(a1, a2)</span><span class="type-signature"> &rarr; {Array.&lt;Array.&lt;Number>>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Divide a1 by a2 and return the result.</p>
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
|
<span class="param-type">Number</span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>a2</code></td>
<td class="type">
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
|
<span class="param-type">Number</span>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L331">lineno 331</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L163">lineno 163</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L135">lineno 135</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L149">lineno 149</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L174">lineno 174</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L503">lineno 503</a>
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
<h4 class="name" id="isInvertible"><span class="type-signature">&lt;static> </span>isInvertible<span class="signature">(arrays)</span><span class="type-signature"> &rarr; {Boolean}</span></h4>
</dt>
<dd>
<div class="description">
<p>Is it possible to invert the given 2D array?</p>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L530">lineno 530</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L186">lineno 186</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L121">lineno 121</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L211">lineno 211</a>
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
<p>Multiply two 2D arrays and return the result.</p>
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
|
<span class="param-type">Number</span>
</td>
<td class="description last"></td>
</tr>
<tr>
<td class="name"><code>a2</code></td>
<td class="type">
<span class="param-type">Array.&lt;Array.&lt;Number>></span>
|
<span class="param-type">Number</span>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L295">lineno 295</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L425">lineno 425</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L281">lineno 281</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L478">lineno 478</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L443">lineno 443</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/arrays.js#L336">lineno 336</a>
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