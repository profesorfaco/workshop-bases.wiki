<h4>JS (JavaScript)</h4>

<p>Javascript es un lenguaje de programación que, origintalmente, se ejecuta del <a href="https://es.wikipedia.org/wiki/Lado_del_cliente">lado del cliente</a>. Cuando <a href="https://developer.mozilla.org/es/docs/Web/JavaScript/Guide">JavaScript</a> se ejecuta, no modifica directamente el código fuente de la página web sino que el <a href="https://es.wikipedia.org/wiki/Document_Object_Model">DOM</a> de la misma; podemos seguirle la pista a esta ejecución mediante la <a href="https://transferwise.com/es/help/article/2247654/tecnico-navegador/como-abrir-la-consola-de-tu-navegador">Consola de JavaScript</a> que incluyen los navegadores.</p>

<p>El código JavaScript se puede incluir en los elementos HTML, como variable de un atributo. Así, por ejemplo, puedo tener:</p>

<button type="button">Un botón SIN JavaScript</button>

<p>Este primer botón, sólo usa HTML:</p>

<pre><code>&lt;button type="button"&gt;
Un botón SIN JavaScript
&lt;/button&gt;</code></pre>

<p id="cambio">Pero puedo tener otro botón, que cambiará el contenido de este párrafo de <code>id="cambio"</code>, con un click, gracias a JavaScript:</p>

<button type="button" onclick='document.getElementById("cambio").innerHTML = "¡Hola mundo!"'>Un botón CON JavaScript</button>

<p>En este segundo botón, se agrega, como variable del atributo <code>onclick</code>, algo de JavaScript:</p>

<pre><code>&lt;button type="button" <span>onclick='document.getElementById("cambio").innerHTML = "¡Hola mundo!"'</span>&gt;
Un botón CON JavaScript
&lt;/button&gt;</code></pre>

<p>También se puede incluir o vincular el código JavaScript en el documento HTML, entre etiquetas <code>&lt;script&gt;&lt;/script&gt;</code>.</p>

<p>Así, por ejemplo, puedo encargarle a JavaScript que me recuerde la cifra exacta de Ossandón: "<span id="cifra"></span>".</p>

<p>Para esto, se escribe al terminar el párrafo anterior, después de los dos puntos y entre comillas:</p>

<pre><code>&lt;span id="cifra"&gt;&lt;/span&gt;</code></pre>

<p>Y se incluye en este documento HTML, lo siguiente:</p>

<pre><code>&lt;script&gt;<span>
var a = "Cuatro mil trescientos cuarenta";
var b = "cuatro mil quinientos millones";
var c = "cinco dólares";
var ossandon = a + ' y ' + b + ' coma ' + c;
document.getElementById("cifra").innerHTML = ossandon;
</span>&lt;/script&gt;
</code></pre>

<script>
var a = "Cuatro mil trescientos cuarenta";
var b = "cuatro mil quinientos millones";
var c = "cinco dólares";
var ossandon = a + ' y ' + b + ' coma ' + c;
document.getElementById("cifra").innerHTML = ossandon;
</script>

<p>Estos son ejemplos muy sencillos de lo que se puede lograr con este lenguaje de programación. Hacer algo mayor exige dedicarle tiempo, como a la cocina,
  donde no es lo mismo hacer un huevo revuelto que una pavo relleno. Sin embargo, así como uno se puede comprar un pote de “Maruchan”,
  en JavaScript uno puede usar bibliotecas (librerías) para saltarse las complicaciones de la programación.
  Una de las bibliotecas de JavaScript más usadas por los diseñadores es <a href="http://jqueryui.com/demos/">jQuery</a>, con ella se pueden agregar a sus páginas varias interacciones, widgets, efectos y utilidades.</p>