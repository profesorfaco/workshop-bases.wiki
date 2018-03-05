<p>Javascript es un lenguaje de programación que, origintalmente, se ejecuta del <a href="https://es.wikipedia.org/wiki/Lado_del_cliente">lado del cliente</a>. Cuando <a href="https://developer.mozilla.org/es/docs/Web/JavaScript/Guide">JavaScript</a> se ejecuta, no modifica directamente el código fuente de la página web sino que el <a href="https://es.wikipedia.org/wiki/Document_Object_Model">DOM</a> de la misma; podemos seguirle la pista a esta ejecución mediante la <a href="https://transferwise.com/es/help/article/2247654/tecnico-navegador/como-abrir-la-consola-de-tu-navegador">Consola de JavaScript</a> que incluyen los navegadores.</p>

Cuando [JavaScript](https://developer.mozilla.org/es/docs/Web/JavaScript/Guide) se ejecuta, no modifica directamente el código fuente de la página web sino que el [DOM](https://es.wikipedia.org/wiki/Document_Object_Model) de la misma; podemos seguirle la pista a esta ejecución mediante la [Consola de JavaScript](https://transferwise.com/es/help/article/2247654/tecnico-navegador/como-abrir-la-consola-de-tu-navegador) que incluyen los navegadores.

El código JavaScript se puede incluir en los elementos HTML, como variable de un atributo. Así, por ejemplo, puedo tener:

<pre><code>&lt;button type="button" <span>onclick='document.getElementById("cambio").innerHTML = "¡Hola mundo!"'</span>&gt;
Un botón CON JavaScript
&lt;/button&gt;</code></pre>

<p>También se puede incluir o vincular el código JavaScript en el documento HTML, entre etiquetas <code>&lt;script&gt;&lt;/script&gt;</code>.</p>

<p>Así, por ejemplo, puedo encargarle a JavaScript que me recuerde la cifra de Ossandón:</p>

<pre><code>&lt;script&gt;<span>
var a = "Cuatro mil trescientos cuarenta";
var b = "cuatro mil quinientos millones";
var c = "cinco dólares";
var ossandon = a + ' y ' + b + ' coma ' + c;
document.getElementById("cifra").innerHTML = ossandon;
</span>&lt;/script&gt;
</code></pre>

Ahora, para entender algo de programación, haremos algunas pruebas con un documento html, en donde he incluido algo de CSS y JavaScript. 

Para evitar la angustia de lo que significaría pensar en aprender JavaScript, les comento que es común que existen muchas alternativas para reducir el trabajo con JavaScript a la medida de lo justo y necesario. Así, por ejemplo, se pueden usar librerías (bibliotecas) de JavaScript. Una de las más usadas por los diseñadores es [jQuery](http://jquery.com/), con ella podrán disponer de sliders, acordeones, tabs y otros elementos de interacción que ya vienen preparados (como una sopa para uno, una pasta 3 minutos, un Maruchan, etc.)

Pueden encontrar tutorial básico de [jQuery](http://jquery.com/) en http://web.tursos.com/tutorial-jquery-rapido-facil-lo-basico/