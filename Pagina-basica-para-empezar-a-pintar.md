Una pagina en la web se la puede separar en tres aspectos bien definidos.

  * **Contenido**: Texto, imágenes, video, sonido.
  * **Presentación**: Como se debe ver el contenido arriba mencionado en la pantalla o como comunicárselo incluso a alguien que no puede ver.
  * **Interacción**: Como el contenido y la presentación cambian de acuerdo a las acciones de los usuarios.

Hay tres lenguajes diferentes que se utilizan para crear una pagina web. Cada uno diseñado especificamente para describir estos tres aspectos básicos.

  * **HTML**: Lenguaje que sirve para declarar el contenido de un documento. Se manejan elementos como ```<p>``` párrafos, ```<img>``` imágenes, ```<strong>``` textos remarcados, ```<canvas>``` superficies en blanco para pintar cualquier cosa y existen varios tipos adicionales de elementos. Actualmente deben haber entre 150 a 200 tipos de elementos diferentes en HTML5. 
  * **CSS**: Este lenguaje sirve para declarar como se deben mostrar en pantalla, en impresora, o dictar (en caso de personas no videntes) los elementos declarados con HTML. Por ejemplo puedo decir que los parrafos tengan color de fondo azul, con texto rojo cursivo y 2cm de margen arriba y a la derecha. Estas declaraciones normalmente se incluyen dentro de un elemento HTML especial llamado ```<style>```.
  * **Javascript**: Se utiliza el javascript para modificar el documento interactivamente una vez que se haya cargado en el navegador y/o también para pintar en un ```<canvas>```, por ejemplo. Las instrucciones de Javascript normalmente se incluyen dentro de un elemento HTML llamado ```<script>```.

A continuación muestro un ejemplo de un documento mínimo que permite empezar a experimentar con pintar cosas en la pantalla dentro de un navegador. Pueden copiar el código y pegarlo en un archivo con extensión .html para abrirlo en un navegador.


Primero creamos un documento de HTML mínimo. Esto incluye una zona para el encabezado y otra para el cuerpo, que aun esta vacío. En el encabezado definimos el titulo de la pagina, en el cuerpo pondremos el resto mas adelante.

[demo](http://espaciocasanave.github.io/contenido/samples/empty.html) 
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>El titulo de la página...</title>
  </head>

  <body>
  </body>
</html>
```

A continuación agregamos un elemento `<canvas>` dentro del `<body>` que servirá de superficie de dibujo mas adelante. Ya nomas le asignamos el nombre 'visuales' para poder referirnos a el mas adelante.

[demo](http://espaciocasanave.github.io/contenido/samples/canvas.html) 
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>El titulo de la página...</title>
  </head>

  <body>
    <canvas id="visuales"></canvas>
  </body>
</html>
```

Aunque ya se encuentra en la pagina, no se puede ver nada ya que no especificamos un color diferente para el fondo del `<canvas>`. A continuación creamos un elemento `<style>` donde definiremos la apariencia de la pagina. Elegiremos un fondo negro para los `<canvas>`.

[demo](http://espaciocasanave.github.io/contenido/samples/canvas2.html) 
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>El titulo de la página...</title>
    <style>
      canvas {
        background: black;
      }
    </style>
  </head>

  <body>
    <canvas id="visuales"></canvas>
  </body>
</html>
```

Ahora se puede ver el `<canvas>` en la pagina. También descubrimos que la pagina tiene un margen que pasamos a eliminar.

[demo](http://espaciocasanave.github.io/contenido/samples/margins.html) 
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>El titulo de la página...</title>
    <style>
      html, body {
        position: absolute;
        margin: 0;
      }
      canvas {
        background: black;
      }
    </style>
  </head>

  <body>
    <canvas id="visuales"></canvas>
  </body>
</html>
```

Queremos que el `<canvas>` ocupe toda la pantalla. De paso nos aseguramos que todo el documento lo haga.

[demo](http://espaciocasanave.github.io/contenido/samples/dimensions.html) 
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>El titulo de la página...</title>
    <style>
      html, body, canvas {
        position: absolute;
        width: 100%;
        height: 100%;
        margin: 0;
      }
      canvas {
        background: black;
      }
    </style>
  </head>

  <body>
    <canvas id="visuales"></canvas>
  </body>
</html>
```

Nuestro documento se encuentra ahora listo para agregar el dinamismo utilizando javascript dentro de un `<script>`.

[demo](http://espaciocasanave.github.io/contenido/samples/complete.html) 
```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>El titulo de la página...</title>
    <style>
        html, body, canvas {
            position: absolute;
            width: 100%;
            height: 100%;
            margin: 0;
        }
        canvas {
            background: black;
        }
    </style>
  </head>

  <body>
    <canvas id="visuales"></canvas>

    <script>
    // Variables utilizadas para determinar como pintar cada cuadro.
    // Por el momento solo 'p' (para acordarme que me refiero a 'posición')
    var p = 0;

    // Preparar superficie de dibujo.
    // Para empezar pueden ignorar tranquilamente esta parte.
    // Por ahora lo que importa es que 'ctx' tiene lo que
    // necesitamos para pintar en el <canvas> llamado 'visuales'.
    var visuales = document.getElementById('visuales');
    var ctx = visuales.getContext('2d');
    visuales.width = visuales.clientWidth;
    visuales.height = visuales.clientHeight;
    var W = visuales.width;
    var H = visuales.height;

    // como actualizar las variables antes de pintar
    function actualizar() {
        p = p + 1;
    }

    // motor de dibujo
    function pintar() {
        // Ejecutar la función de arriba así se actualicen las variables.
        actualizar();

        // Borrar la imagen anterior antes de pintar el próximo cuadro.
        // Pueden probar ver que pasa si eliminan esta linea.
        ctx.clearRect(0,0,W,H);  

        // Elegir el color rojo para las próximas operaciones
        ctx.fillStyle = 'red';  

        // Llenar un cuadrado de 100px de largo y posicion
        // según el valor de 'p' y del color elegido arriba.
        ctx.fillRect(p, p, 100, 100);

        // Agendar próximo cuadro dentro de 16ms (60 cuadros x seg).
        // Para hacerlo le paso el nombre de la función que tiene que
        // ejecutar cuando llegue el momento de pintar el próximo cuadro.
        // No es coincidencia que haya elegido que se llame 'pintar' jeje.
        window.requestAnimationFrame(pintar);  
    }

    // lanzar motor (ejecutar 'pintar' por primera vez, luego se autoagenda)
    pintar();
    </script>
  </body>
</html>
```