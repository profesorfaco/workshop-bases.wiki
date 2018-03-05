<p>CSS es Hojas de Estilo en Cascada (Cascading Style Sheets), un lenguaje utilizado para describir la presentación de documentos HTML. <strong>Su bloque constructivo más básico es la regla CSS</strong>. Cada regla CSS se escribe así:</p>

<pre><code>selector{propiedad:valor;}</code></pre>

Con CSS puedo definir que el elemento `<h1>hola mundo</h1>` se presente con [Helvetica](https://www.w3schools.com/cssref/css_websafe_fonts.asp), [cuerpo de 2 **em**](https://es.wikipedia.org/wiki/Em_(tipograf%C3%ADa)), y en [rojo](https://en.wikipedia.org/wiki/Web_colors):
```
h1{
font-family: Helvetica, sans-serif; 
font-size: 2em;
color: rgb(255,0,0);
}
```
En este caso, el selector es `h1` y la declaración es todo lo contenido entre paréntesis de llave `{…}`

Como pueden ver, la declaración contiene dentro suyo otros pares (**propiedad** y **valor**), separados unos de otros mediante punto y coma `;`.

<p>Para cumplir con su función, el CSS necesita conectarse con el HTML, y hacerlo:</p>
<ul>
<li>a nivel de cada regla; y</li>
<li>a nivel de conjunto de reglas.</li>
</ul>

<p><strong>Veamos primero la conexión a nivel de cada regla:</strong></p>

<p>Una regla CSS puede apuntar a un elemento HTML mediante su selector. Si en el HTML queremos afectar a <code>&lt;body&gt;todo lo visible dentro de la ventana&lt;body&gt;</code>, en CSS escribimos:</p>

<pre><code><span>body</span>{
  font-family:Helvetica, Arial, sans-serif;
}
</code></pre>

<p>Una regla CSS puede apuntar a una parte de un elemento HTML (pseudoelemento). Si en el HTML queremos afectar a la primera línea de un <code>&lt;p&gt;párrafo&lt;p&gt;</code>, en CSS escribimos:</p>

<pre><code>p<span>::first-line</span>{
  text-transform: uppercase;
}
</code></pre>

<p>Una regla CSS puede apuntar a un estado espacial del elemento (pseudoclase). Si en el HTML queremos afectar a un <code>&lt;a&gt;vínculo&lt;a&gt;</code> mientras el mouse se posa encima, en CSS escribimos:</p>

<pre><code>a<span>:hover</span>{
  text-decoration: underline;
}
</code></pre>

<p>Una regla CSS puede apuntar a cualquier elemento que tenga una clase (class) determinada. Así podemos afectar a un <code>&lt;p <span>class=&quot;alumna&quot;</span>&gt;párrafo&lt;/p&gt;</code>, una <code>&lt;div <span>class=&quot;alumna&quot;</span>&gt;división&lt;/div&gt;</code> o cualquier otro elemento:</p>

<pre><code><span>.</span>alumna{
  border:5px solid rgba(255,255,255,1);
}
</code></pre>

<p>Una regla CSS puede apuntar a cualquier elemento que tenga una identidad (id) determinada. La diferencia con el caso anterior, es que se recomienda entregarle a un único elemento una identidad:</p>

<pre><code><span>#</span>mariana{
  color:rgba(255,200,200,1);
}
</code></pre>

<p><strong>Veamos ahora la conexión a nivel de conjunto de reglas CSS.</strong></p>

<p>Bien puedes agregar un poco entre las líneas de código en el cuerpo (body) del HTML, usando atributos y variables:</p>

<pre><code>&lt;p <span>style=&quot;color:red;&quot;</span>&gt;esto es un párrafo&lt;/p&gt;</code></pre>

<p>Mejor sería hacerlo una vez para todo el documento dentro de la cabeza (head) del documento HTML:</p>

<pre><code>&lt;style&gt;
body{
  color:white;
  background:black;
  font-family:Helvetica, Arial, sans-serif;
  font-size:1em;
}

#mariana{
  color:rgba(255,200,200,1);
}

&lt;/style&gt;
</code></pre>

<p>Pero lo más efectivo sería trabajar en un documento CSS independiente, que se vincule con uno o varios documentos HTML</p>

<pre><code>&lt;link rel=&quot;stylesheet&quot; href=&quot;estilo.css&quot; type=&quot;text/css&quot;&gt;</code></pre>

<figure>
<img src="http://mujeresymas.cl/wp-content/uploads/2015/07/Qu%C3%A9-me-pongo-800x500_c.png">
<figcaption>En analogía, CSS es una hoja de instrucciones que se pega en la puerta del closet del HTML, hoja que le indica qué debe ponerse.</figcaption>
</figure>