<p>HTML es Lenguaje de Marcado para Hipertextos (HyperText Markup Language). <strong>Su bloque constructivo más básico es el elemento</strong>. Cada elemento de HTML se escribe, generalmente, entre etiquetas:</p>

<pre><code>&lt;etiqueta&gt;<span>contenido</span>&lt;/etiqueta&gt;</code></pre>

<p>Así, <strong>cada elementos HTML es un "sandwich"</strong>, con las etiquetas como rebanadas de pan, y el contido como relleno. Con estos "sadwiches" definimos qué se ve en una página web. Por ejemplo:</p>

<pre><code>&lt;p&gt;<span>esto es un párrafo</span>&lt;/p&gt;</code></pre>

<p><strong>Aunque también hay elementos HTML</strong> que nos obligan a cambiar la analogía del sandwich por <strong>canapé</strong>:</p>

<pre><code>&lt;etiqueta&gt;</code></pre>

<p>Ejemplos de estos elementos como "canapé", son:</p>

<pre><code>&lt;meta&gt;</code>, <code>&lt;hr&gt;</code>, <code>&lt;br&gt;</code>, <code>&lt;img&gt;</code> </pre>

<p>Si extendemos la analogía, podemos decir que cada elemento, puede estar determinado por uno o varios atributos incluídos en su primera o única rebanada de pan; y cada atributo tiene su variable.</p>

<p>Como canapé:</pre>

<pre><code>&lt;etiqueta atributo=&quot;variable&quot;&gt;</code></pre>

<p>Como sandwich:</p>

<pre><code>&lt;etiqueta atributo=&quot;variable&quot;&gt;<span>contenido</span>&lt;/etiqueta&gt;</code></pre>

<p>Deben notar que atributos y variables se escriben en la primera etiqueta, la de apertura, nunca en la de cierre.</p>

<p>Mediante atributos y variables pueden cambiar un simple párrafo a uno que tenga las características de una clase &quot;alumna&quot; y la identidad de &quot;mariana&quot;.</p>

<pre><code>&lt;p class=&quot;alumna&quot; id=&quot;mariana&quot;&gt;<span>esto es un párrafo</span>&lt;/p&gt;</code></pre>

<p>Estas variables, alumna y mariana, por sí mismas no significan nada, en otro lugar habría que entregarles un significado.</p>

<p>Atributos y variables también nos permiten establecer vínculos y recursos. Así, por ejemplo, puedo establecer un recurso de imagen que se llama &quot;selfie&quot;, que tiene extensión &quot;jpg&quot;, e indicar que un clic en ella me "lleve" a Google:</p>

<pre><code>&lt;a href=&quot;http://www.google.cl&quot;&gt;<span>&lt;img src=&quot;selfie.jpg&quot;&gt;</span>&lt;/a&gt;</code></pre>

<p>En el ejemplo anterior podrán notar que hay un elemento dentro de otro elemento. Por eso que algunas personas suelen evitar la analogía del sandwich y el canapé, y prefieren usar la analogía de las matrioskas, para insistir en que describir una página web es meter elementos dentro de elementos dentro de elementos…</p>

<figure>
<img src="https://www.slavorum.org/wp-content/uploads/2014/09/7011__2.jpg">
</figure>

- - - - - 

#### Para más información, se recomienda consultar:

- [Introducción a HTML](https://developer.mozilla.org/es/docs/Learn/HTML/Introduccion_a_HTML)

- [HTML Tutorial | w3schools.com](https://www.w3schools.com/html/default.asp)

- [Element Index | HTML5 Doctor](http://html5doctor.com/element-index/)

- [HTML5 Cheat Sheet](https://websitesetup.org/HTML5-cheat-sheet.pdf)