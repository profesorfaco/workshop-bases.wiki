jQuery es una [biblioteca](https://es.wikipedia.org/wiki/Biblioteca_(informática)) de JavaScript que simplifica la manipulación del DOM, el manejo de eventos, el desarrollo de animaciones y el uso de AJAX (Asynchronous JavaScript And XML).

jQuery se puede incluir o vincular a una página web entre etiquetas `<script></script>`. Y funcionará si y solo si ya ha sido vinculada la biblioteca correspondiente: 

```
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.3.1/jquery.min.js"></script>
<script>
//Aquí puedes usar jQuery
</script>
```
Luego, para utilizar esta biblioteca hay que recordar que, en una oración, el sujeto es quien realiza la acción o de quien se dice algo. Mientras que el predicado describe la acción que realiza el sujeto o lo que se dice del sujeto. Habiendo recordado eso, será fácil comprender qué puede resultar de esto: 

```$("sujeto").predicado();```

Por ejemplo, el sujeto puede ser un título primario (h1), al que se le puede pintar de rojo (#ff0000):  

```$("h1").css("color","#ff0000")```. 



Para más información, se recomienda consultar:

- [How jQuery Works](https://learn.jquery.com/about-jquery/how-jquery-works/)


