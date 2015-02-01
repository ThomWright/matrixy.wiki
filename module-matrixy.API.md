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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L119">lineno 119</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L110">lineno 110</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L100">lineno 100</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L85">lineno 85</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L63">lineno 63</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L366">lineno 366</a>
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
<h4 class="name" id="determinantOf"><span class="type-signature">&lt;static> </span>determinantOf<span class="signature">(matrix)</span><span class="type-signature"> &rarr; {Number}</span></h4>
</dt>
<dd>
<div class="description">
<p>Return the determinant of the given <a href="module-matrixy.html#Matrix"><code>module:matrixy.Matrix</code></a>.</p>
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
<td class="description last"><p>Square matrix</p></td>
</tr>
</tbody>
</table>
<dl class="details">
<dt class="tag-source">Source:</dt>
<dd class="tag-source"><ul class="dummy">
<li>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L418">lineno 418</a>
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
<h4 class="name" id="dividedBy"><span class="type-signature">&lt;static> </span>dividedBy<span class="signature">(matrix)</span><span class="type-signature"> &rarr; {<a href="module-matrixy.html#MatrixOperation">module:matrixy.MatrixOperation</a>}</span></h4>
</dt>
<dd>
<div class="description">
<p>Infix function to divide a Matrix by another</p>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L346">lineno 346</a>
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
<pre class="prettyprint"><code>c = a(dividedBy(b)); // JavaScript
c = a dividedBy b # CoffeeScript</code></pre>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L131">lineno 131</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L206">lineno 206</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L246">lineno 246</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L398">lineno 398</a>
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
<h4 class="name" id="isInvertible"><span class="type-signature">&lt;static> </span>isInvertible<span class="signature">(matrix)</span><span class="type-signature"> &rarr; {Boolean}</span></h4>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L408">lineno 408</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L226">lineno 226</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L236">lineno 236</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L312">lineno 312</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L196">lineno 196</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L186">lineno 186</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L296">lineno 296</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L145">lineno 145</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L216">lineno 216</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L378">lineno 378</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js">matrixy.js</a>
<span>, </span>
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L328">lineno 328</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L388">lineno 388</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L349">lineno 349</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L41">lineno 41</a>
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
<a href="https://github.com/ThomWright/matrixy/blob/master/matrixy.js#L49">lineno 49</a>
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