# Guia del framework CSS responsivo de *El Cultivo* 

# La reticula

Un framework para páginas web es una estructura prediseñada para apoyar el desarrollo de sitios responsivos, aplicaciones y servicios web. Este tipo de frameworks intenta aliviar el exceso de carga asociado con actividades comunes usadas en desarrollo web, con la reutilización de códigos predeterminados.

## Elementos principales del Framework

Este framework está compuesto por cuatro elementos esenciales: filas, cuadriculas, columnas y cuadros.

* Las **filas** se obtienen mediante la clase *row* (fila) y la cantidad que tenga nuestro sitio depende del número de veces que usemos esta categoría en un contenedor.
 * Las filas tiene un ancho predeterminado que puede ser modificado según las necesidades del producto final. Por defecto 100%.
 * Las filas contienen los margenes externos de la [retícula](http://es.wikipedia.org/wiki/Ret%C3%ADcula); los cuales se generan mediante la propiedad `padding` y se definen en pixeles mediante el valor `$base-px` en el archivo *config.scss*.
* Las **columnas** se obtienen mediante la case *columns* (columnas) y la cantidad que tenga el sitio es definido por el diseñador. Por defecto 12.
 * Para configurar el número de columnas del sitio se debe modificar en la variable `$cols` en el documento *config.scss*.
 * El ancho de cada columna se fija en porcentaje y depende del numero total de columnas y de los espacios entre ellas que tenga la pagina.
 * Los espacios entre las columnas se generan por medio de la propiedad `margin-left` asociada a cada columna y es un porcentaje fijo entre la margen de la fila y el ancho máximo del sitio.
 * Por su naturaleza las columnas deben estar contenidas dentro de una fila.
 * Las columnas son objetos con propiedad `float: left;`, por lo cual se alinean automáticamente para generar la retícula. 
* Las **cuadriculas** se obtienen mediante la clase *cuadricula* y se comportan de manera similar a una fila.
 * El ancho de una cuadricula es el ancho de una fila mas un espacio entre columnas.
 * A diferencia de las filas las cuadriculas no pueden ser el contenedor principal por lo que necesitan estar contenidas dentro una fila.
 * Tienen como objetivo evitar que los contenidos de niveles inferiores dentro de una fila pierdan su alineación.
* Los **cuadros** se obtienen mediante la clase *cuadro* se comportan  de manera similar a una columna y el numero de ellas en un sitio es igual al numero de columnas.
 * A diferencia de las columnas los espacios entre los cuadros se generan por medio de la propiedad `margin-rigth` y miden lo mismo que una columna.

![Documento con 6 columnas](https://www.googledrive.com/host/0B08Ti7HpZeMeVjVmZWZvMDlfN3M) 

*ej.* Documento con 6 columnas

## Parámetros que puede tener una columna:

Para que un elemento de nuestro sitio sea susceptible a las columnas tiene que tener la clase *column* y contar con un parámetro que defina su ancho y otro para su posición.

### Ancho de los elementos 

El ancho de los elementos de define por medio de clases con los siguientes prefijos: 

 * **chico-** Ancho que tendrá el elemento cuando el sitio se encuentre en una ventana con resoluciones menores a `$break-chico`.
 * **mediano-** Ancho que tendrá el elemento cuando el sitio se encuentre en una ventana con resoluciones menores a `$break-medio`.
 * **grande-** Ancho que tendrá el elemento cuando el sitio se encuentre en una ventana con resoluciones menores a `$break-grande`.

y el numero columnas que tendrá el elemento.

![Objeto de 6 columnas de ancho](https://www.googledrive.com/host/0B08Ti7HpZeMeV0RGd2M5ek1VaHc)  
*ej.*
```HTML
<div class=”row”>
	<div class=”columns grande-6”> </div>
</div> 
```

![Dos Objetos uno de dos columnas de ancho y otro de cuatro ](https://www.googledrive.com/host/0B08Ti7HpZeMeU3VsYkx5QlE0eVk) 
*ej.*
```HTML
<div class=”row”>
	<div class=”columns grande-2”> </div>
	<div class=”columns grande-4”> </div>
</div> 
```

### Posición de los elementos 

La posición los elementos en función de las columnas se define por medio de clases con los siguientes prefijos: 

 * **empuja-chico-** Ubicación que tendrá el elemento cuando el sitio se encuentre en una ventana con resoluciones menores a `$break-chico`.
 * **empuja-medio-** Ubicación que tendrá el elemento cuando el sitio se encuentre en una ventana con resoluciones menores a `$break-medio`.
 * **empuja-grande-** Ubicación que tendrá el elemento cuando el sitio se encuentre en una ventana con resoluciones menores a `$break-grande`.

 y el numero columnas vacías (ya con espacios)  que tendrá el elemento a la izquierda.

![Objeto de cuatro columnas de ancho y dos a la derecha](https://www.googledrive.com/host/0B08Ti7HpZeMecjZ4SGh5UktRR1k)  
*ej.*
```HTML
<div class=”row”>
	<div class=”columns grande-4 empuja-grande-2”> </div>
</div> 
```

También se pueden posicionar los elementos en relación fila en la que se encuentran con la clase *centered*  que lo ubica en el centro de la misma.
 * Para evitar errores se recomienda que el elemento que contenga esta clase se de un ancho par si el numero total de columnas es par y un impar si el total de columnas es impar. 

 ![Objeto de dos columnas de ancho centrado](https://www.googledrive.com/host/0B08Ti7HpZeMeU3VsYkx5QlE0eVk) 
*ej.*
```HTML
<div class=”row”>
	<div class=”columns grande-2 centered”> </div>
</div> 
```

Finalmente la clase *centrado* hace que el contenido se dentro del elemento quede centrado vertical y horizontalmente.

![Dos objetos con contenido centrado](https://www.googledrive.com/host/0B08Ti7HpZeMeT0lCS1hRSzRkc2c) 
*ej.*
```HTML
<div class=”row”>
	<div class=”columns grande-3 empuja-grande-1 centrado”> ¡HOLA! </div>
	<div class=”columns grande-2 centrado”> ¡HOLA! </div>
</div> 
```
## Estilos del Framework

Los estilos  del framework se definen en [SASS](http://sass-lang.com/) (Syntactically Awesome Stylesheets) una extensión del lenguaje [CSS](http://es.wikipedia.org/wiki/Hoja_de_estilos_en_cascada) que ayuda a facilitar el uso de estilos y que es necesario para Ultraligero. SASS (en el amplio contexto de ambas sintaxis) extiende CSS proveyendo de varios mecanismos que están presentes en los lenguajes de programación tradicionales, particularmente lenguajes orientados a objetos, no disponible para CSS como tal.

Para poder visualizar SASS es necesario que sea compilado ya que los navegadores no lo soportan por sí mismos. Para más información de Sass y los compiladores que soportan este formato  [ver guia de Sass](http://sass-lang.com/guide).

### Modificando el documento de configuración *_CONFIG.SCSS*

* **$border-debug** Esta opción permite ver las filas, cuadriculas, cuadros y columnas con bordes para entender cómo se organiza el sitio web.
* **$base** y **$base-px** Tamaño base. Estos parámetros cambian la separación entre columnas y el margen lateral en las filas
* **$row-max-width** y **$min-device-width** Tamaños mínimos. Indican el ancho máximo y mínimo que tendrá el sitio.
 * $row-max-width Se utilizan para calcular el ancho de las filas y todos los tamaños de ajustan a la proporción entre la base y esta unidad. $base-porcentaje: percentage($base-px / $row-max-width); // no cambiar
* **$cols:** Define el numero de columnas que tendra la pagina.
* **$tamanos** *Mod Scale* define la lista de tamaños posibles de usar en el sitio. Esta variable se utiliza por medio de la función `tamano()`. [ver lista completa](http://modularscale.com/scale/?px1=17&px2=14&ra1=1.618&ra2=0)
* **$break-chico** , **$break-medio** y **$break-grande** Determinan las medidas para el tamaño de pantalla chica, mediana y grande respectivamente.
* **$color-destacado** , **$color-destacado2** , **$color-fondo** , **$color-texto** , **$color-principal** y **$color-claro** Determinan los colores principales del sitio.
* **$fuente-sans** , **$fuente-cond** y **$fuente-serif** Definen las tipografías usadas en el framework