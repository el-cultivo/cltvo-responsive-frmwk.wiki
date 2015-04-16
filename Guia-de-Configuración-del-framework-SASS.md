# Modificando el documento de configuración *_CONFIG.SCSS*

* **$border-debug** Esta opción permite ver las filas, cuadriculas, cuadros y columnas con bordes para entender cómo se organiza el sitio web.
* **$base** y **$base-px** Tamaño base. Estos parámetros cambian la separación entre columnas y el margen lateral en las filas
* **$row-max-width** y **$min-device-width** Tamaños mínimos. Indican el ancho máximo y mínimo que tendrá el sitio.
 * $row-max-width Se utilizan para calcular el ancho de las filas y todos los tamaños de ajustan a la proporción entre la base y esta unidad. $base-porcentaje: percentage($base-px / $row-max-width); // no cambiar
* **$cols:** Define el numero de columnas que tendra la pagina.
* **$tamanos** *Mod Scale* define la lista de tamaños posibles de usar en el sitio. Esta variable se utiliza por medio de la función `tamano()`. [ver lista completa](http://modularscale.com/scale/?px1=17&px2=14&ra1=1.618&ra2=0)
* **$break-chico** , **$break-medio** y **$break-grande** Determinan las medidas para el tamaño de pantalla chica, mediana y grande respectivamente.
* **$color-destacado** , **$color-destacado2** , **$color-fondo** , **$color-texto** , **$color-principal** y **$color-claro** Determinan los colores principales del sitio.
* **$fuente-sans** , **$fuente-cond** y **$fuente-serif** Definen las tipografías usadas en el framework