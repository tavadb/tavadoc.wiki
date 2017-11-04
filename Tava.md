# Contenido
- [Tava](#tava)  
  * [Descripción](#descripción)  
  * [Pantalla de Inicio](#pantalla-de-inicio)  
- [Proyecto](#proyecto)  
  * [Creación de un Proyecto](#creación-de-un-proyecto)
  * [Cerrar un Proyecto](#cerrar-un-proyecto)  
  * [Abrir un Proyecto](#abrir-un-proyecto)  
  * [Eliminar un Proyecto](#eliminar-un-proyecto)  
  * [Ocultar un Proyecto](#ocultar-un-proyecto)  
  * [Desocultar un Proyecto](#desocultar-un-proyecto)  
- [Archivos Resultados](#archivos-resultados)  
  * [Agregar un archivo de resultado](#agregar-un-archivo-de-resultado)  
- [Vista](#vista)  
  * [Creación de nueva Vista](#creación-de-nueva-vista)  
  * [Trabajando con una Vista](#trabajando-con-una-vista)  
  * [Configuración de una gráfica](#configuración-de-una-gráfica)  
  * [Visualización de una Gráfica](#visualización-de-una-gráfica)  
  * * [Fuente de Datos: Iteraciones](#fuente-de-datos-iteraciones)  
  * * [Fuente de Datos: Clusters](#fuente-de-datos-clusters)  
  * * *  [Reordenación de Ejes](#reordenación-de-ejes)  
  * * *  [Resaltado de una observación](#resaltado-de-una-observación)  

# Tava
## Descripción
Tava es una herramienta Open Source que provee análisis visual para resultados de
Problemas de Optimización MultiObjetivos (MOPs) mediante la utilización de gráficos
y algoritmos de clusterización.

## Pantalla de Inicio
Al iniciar la aplicación y luego del diálogo de carga del proyecto se nos presenta la
ventana de inicio de la aplicación:

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image46.png" width="601.70px" heigth="425.33px" align="middle">

La ventana se encuentra constituida de la siguiente manera:
* Panel Izquierdo o Explorador de Proyectos: aquí tendremos el árbol jerárquico de proyectos el cual albergará los distintos proyectos con sus respectivos ítems que vayamos creando a medida.
* Panel Derecho o Área de trabajo: es el más importante ya que constituye el espacio de trabajo en la cual serán desplegadas las distintas vistas creadas para realizar los análisis correspondientes a través de las opciones ofrecidas en la vista.

# Proyecto
## Creación de un Proyecto
Para crear un proyecto hacemos clic en el siguiente icono:  

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image28.png" style="width: 524.00px; height: 135.50px;" align="middle">    

A continuación aparecerá la siguiente ventana:  

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image39.png" style="width: 602.00px; height: 493.50px;" align="middle">  

En la misma especificamos el nombre para nuestro Proyecto, por ejemplo “Proyecto_1”, además ya podemos especificar los archivos de resultados para nuestro proyecto en base al formato en el que esté especificado, pero esta parte es opcional, por el momento solo creamos el proyecto sin el archivo haciendo clic en el botón crear.  

Quedando el proyecto creado de la siguiente manera:  

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image6.png" style="width: 601.70px; height: 425.33px" align="middle">  

Un proyecto se compone de las siguientes carpetas:
* Archivos: este ítem albergará los distintos archivos resultados que vayamos asociando al proyecto.
* Vistas: esta carpeta contendrá las vistas en las cuales podremos realizar el análisis visual para el o los archivos resultados sobre los cuales queramos explorar.  

## Cerrar un Proyecto
Si queremos cerrar el proyecto hacemos clic en el siguiente icono:  

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image32.png" style="width: 523.00px; height: 167.00px;" align="middle">  

Quedando  el proyecto cerrado de la siguiente manera:  

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image20.png" style="width: 384.00px; height: 132.00px" align="middle">  

## Abrir un Proyecto
Para abrir un proyecto seleccionamos el que deseamos abrir y hacemos clic en el siguiente icono:  

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image9.png" style="width: 473.00px; height: 137.00px;" align="middle">  

Quedando el proyecto restablecido nuevamente.  

## Eliminar un Proyecto  
Para eliminar un proyecto hacemos clic en el siguiente icono:  

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image42.png" style="width: 418.00px; height: 169.00px;" align="middle">  

Para estar seguros de la acción aparecerá la siguiente ventana de confirmación:  

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image14.png" style="width: 395.00px; height: 154.00px;" align="middle">  

Confirmando se procederá a eliminar el proyecto.  

## Ocultar un Proyecto
En caso que queramos ocultar un proyecto debido a la gran cantidad de los mismos sin que sean eliminados podemos hacerlo realizando clic en el siguiente icono:

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image48.png" style="457.00px; height: 170.00px;" align="middle">  

Aparecerá una ventana para la confirmación de acción:  

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image34.png" style="388.00px; height: 154.00px;" align="middle">  

Confirmando, el proyecto desaparecerá del árbol de proyectos.  

## Desocultar un Proyecto
Para desocultar un proyecto hacemos clic en el siguiente icono:  

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image34.png" style="388.00px; height: 154.00px;" align="middle">  

A continuación aparecerá la siguiente ventana:  

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image24.png" style="600.00px; height: 550.00px;" align="middle">  

Desde la tabla escogemos el o los proyectos los cuales queremos desocultar, una vez seleccionados hacemos clic en el botón Restaurar.
Seguidamente el proyecto aparecerá de vuelta en el árbol de proyectos.

# Archivos Resultados

Los archivos de resultado representan la fuente de dato sobre la cual se querrá realizar los análisis.
Contienen los datos definidos en un formato específico, usualmente separados por un delimitador particular (“,” , “ ”,  “|”, etc). O el formato proveído por la implementación denominado Von Tava, el cual será descrito en secciones posteriores.

## Agregar un archivo de resultado.

Podemos agregar un archivo de resultado por medio de dos maneras:
 * La primera, en el momento de creación de un proyecto ya podemos agregar uno o varios archivos pulsando el botón de Buscar.
 * La segunda, al hacer clic derecho sobre un proyecto seleccionado nos aparecerá una ventana similar a la de creación de un proyecto, pero habilitando solamente la opción de agregación.
A continuación nos aparecerá la ventana del explorador de archivos para seleccionar los archivos resultados a ser agregados.
Una vez seleccionados debemos apreciarlos de la siguiente manera:  

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image44.png" style="601.70px; height: 246.67px;" align="middle">  

Hacemos clic en el botón Aceptar y los datos irán siendo persistidos en la base como lo indica la siguiente figura:

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image36.png" style="279.00px; height: 165.00px;" align="middle">

# Vista

Una vista es la unidad principal de trabajo, la cual involucra a los archivos de resultados a ser analizados bajo diferentes opciones ofrecidas en el espacio de trabajo.
## Creación de nueva Vista

Para crear una nueva vista debemos hacer clic en la carpeta de Vistas de un proyecto y escoger la opción de nueva vista, a continuación aparecerá la siguiente ventana:

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image45.png" style="601.70px; height: 590.67px;" align="middle">

En el campo de entrada Nombre completamos el nombre para nuestra vista, por ejemplo “Vista1”, además, en el panel izquierdo con el título “Resultados Disponibles” escogemos los archivos de resultados que deseamos estén asociados a esta vista. Solo podrán crearse vistas con archivos resultados que involucren la misma cantidad de objetivos.
Quedando por ejemplo:

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image33.png" style="601.70px; height: 590.67px;" align="middle">

Haciendo clic en el botón Next, y pasamos a la siguiente vista.
Para los archivos resultados seleccionados escogemos las iteraciones que deseamos analizar, escogiendo todas o algunas particularmente.

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image8.png" style="width: 601.70px; height: 590.67px;" align="middle">

Una vez finalizada la selección, hacemos clic en el botón Finish, creando la vista y quedando el árbol de proyectos de la siguiente manera:

## Trabajando con una Vista

Comenzamos seleccionando la vista con la que queremos trabajar haciendo doble clic sobre la misma, a continuación debería de aparecer la siguiente pestaña en el área de trabajo:

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image13.png" style="width: 601.70px; height: 425.33px;" align="middle">

Una vista se constituye de las siguientes partes:
 * El panel central albergará las gráficas que se irán desplegando en base a las configuraciones especificadas.
 * La barra de herramientas contiene las opciones de configuración e interacción para las gráficas, además de la selección del tipo de gráfica a ser visualizado.
 * El panel derecho contiene dos listas, la superior, contiene los datos de todas las iteraciones seleccionadas al momento de creación de la vista, un panel medio el cual contiene las opciones de manipulación de datos, creación de clusters, y opciones de visualización; la lista inferior contiene los datos de los clusters generados a partir de los datos seleccionados.
A continuación iremos viendo con mayor detalle cada una de las opciones.
## Configuración de una gráfica

En la barra de herramientas, al hacer clic en el icono de engranaje, aparecerá la siguiente ventana:

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image7.png" style="width: 564.50px; height: 512.00px;" align="middle">

En la primera pestaña contenemos las configuraciones para una Figura, las cuales involucra opciones de tamaño y espaciado de una Figura, la misma se encuentra inicializada con valores por defecto.

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image21.png" style="width: 600.00px; height: 585.00px;" align="middle">

En la siguiente pestaña contenemos opciones para la configuraciones de Ejes, tales como los Bordes, la leyenda, grilla, etc...

# Visualización de una Gráfica

## Fuente de Datos: Iteraciones.

Escogiendo como fuente de datos las iteraciones (radio de Datos) y con el tipo de normalización completa, hacemos clic en el icono de Play y seguidamente se desplegará el siguiente gráfico de Coordenadas Paralelas:

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image31.png" style="width: 602.00px; height: 402.50px;" align="middle">

Mismo resultado obtenemos para los gráficos de radar Chart y Radios respectivamente.

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image10.png" style="width: 601.70px; height: 425.33px;" align="middle">

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image41.png" style="width: 601.70px; height: 425.33px;" align="middle">

En caso de que no queramos visualizar los datos normalizados, cambiamos la opción a Dato Crudo, ejecutamos de vuelta el botón de Play, y la gráfica será actualizada de la siguiente manera:

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image40.png" style="width: 602.00px; height: 394.50px;" align="middle">

Mismo resultado obtenemos para las gráficas de Radar Chart y Radvis.

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image29.png" style="width: 601.70px; height: 425.33px;" align="middle">

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image38.png" style="width: 601.70px; height: 425.33px;" align="middle">

## Fuente de Datos: Clusters.

Escogiendo como fuente de datos la opción de Cluster (radio de Cluster) se habilitan sus correspondientes opciones de configuración.
Podemos escoger entre los algoritmos de clustering por Shape o Kmeans, además se puede especificar la cantidad de clusters que deseamos generar.
Haciendo clic en el botón Generar, se puede observar la manera en que se completa el listado inferior, desplegando las informaciones de nombre de cluster, cantidad de individuos en un cluster, porcentaje respecto al conjunto total, color de cluster y de resumen respectivamente tal como lo muestra la siguiente figura:

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image30.png" style="width: 601.70px; height: 418.67px;" align="middle">

Una vez generados los clusters, tenemos habilitados dos botones que ofrecen opciones de filtrados y visualización para los mismos.
Realizando clic en el botón Seleccionar obtendremos la siguiente ventana:

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image18.png" style="width: 400.00px; height: 390.00px;" align="middle">

La primera opción ofrece la posibilidad de obtener los subconjuntos de datos con la mayor y menor representatividad, una vez especificada la cantidad y pulsando el botón Aceptar, se procederá a actualizar el listado de cluster marcando los grupos afectados.

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image43.png" style="width: 400.00px; height: 390.00px;" align="middle">

La segunda opción ofrece la posibilidad de filtrar los subconjuntos de datos que contengan los mayores y menores valores respecto a los valores objetivos que especifiquemos, la selección se verá reflejada en el listado de clusters.
Realizando clic en el botón Visualizar obtendremos la siguiente ventana:

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image19.png" style="width: 323.65px; height: 398.00px;" align="middle">

En esta ventana configuramos los distintos modos de visualización que deseamos analizar.
Para el modo de visualización para Clusters tenemos opciones de configuración para la figura y también que deseamos observar en la leyenda desplegada.
Encontramos opciones similares para el modo de visualización por Resúmenes:

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image17.png" style="width: 402.00px; height: 559.00px;" align="middle">

También es posible desplegar informaciones de ambos modos de visualización favoreciendo a un análisis más variado.

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image22.png" style="width: 402.00px; height: 589.00px;" align="middle">

Seleccionando algunos clusters para ser visualizados obtenemos la siguiente figura:

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image5.png" style="width: 601.70px; height: 381.33px;" align="middle">

Realizando clic derecho en un registro del listado inferior se despliega un menú ofreciendo opciones relacionadas a los colores del cluster o resumen desplegado. Así como se puede apreciar en la siguiente figura:

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image25.png" style="width: 601.70px; height: 418.67px;" align="middle">

Para todas las opciones se nos despliega una ventana de selección de color para que sean aplicados a los distintos criterios ofrecidos.

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image16.png" style="width: 601.70px; height: 418.67px; " align="middle">

Las dos primeras opciones establecen colores para el cluster y resumen respectivamente, las opciones de unificar colores establecen un mismo color para todos cluster y resumen de la lista, por ejemplo, si escogieramos color negro para los cluster y color rojo para los resumenes, quedarían de la siguiente forma:

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image27.png" style="width: 601.70px; height: 418.67px;" align="middle">

Si generamos clusters para ambos algoritmos de agrupación y seleccionamos algunos de ellos para ser visualizados obtendremos una gráfica similar:

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image37.png" style="width: 601.70px; height: 381.33px;" align="middle">

Podemos visualizar lo mismo tanto como para las gráficas de radar Chart y Radvis.

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image3.png" style="width: 601.70px; height: 381.33px;" align="middle">

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image35.png" style="width: 601.70px; height: 381.33px;" align="middle">

## Reordenación de Ejes

En la barra de herramientas contamos con la opción de reordenamiento y filtrado de ejes, como muestra la siguiente figura:

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image23.png" style="width: 847.02px; height: 570.96px;" align="middle">

Al hacer clic en la opción, se despliega una ventana que nos ofrece la distribución actual de variables o ejes y la posibilidad de realizar una nueva distribución o reodernamiento de los mismos, además es posible visualizar una menor cantidad de variables (hasta 2 variables) permitiendo realizar un análisis más minucioso de los datos.

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image11.png" style="width: 601.70px; height: 417.33px;" align="middle">

El reordenamiento aplicado quedaría de la siguiente manera:

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image4.png" style="width: 601.70px; height: 418.67px;" align="middle">

## Resaltado de una observación.

En la barra de herramientas contamos con la opción de Explorar una solución la cual nos permite resaltar una observación de entre el conjunto de datos, además de brindar más información acerca de su magnitud particular.

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image26.png" style="width: 768.29px; height: 540.91px;" align="middle">

Al hacer clic sobre la opción obtenemos el siguiente resaltado:

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image1.png" style="width: 601.70px; height: 425.33px;" align="middle">

Realizando clic sobre cualquiera de las líneas del conjunto de datos obtenemos el siguiente resaltado:

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image12.png" style="width: 601.70px; height: 425.33px;" align="middle">

Tomando otra línea de ejemplo obtenemos lo siguiente:

<img src="https://github.com/tavadb/tavadoc/blob/master/img/image47.png" style="width: 601.70px; height: 425.33px;" align="middle">

Como podemos observar la herramienta nos ofrece mayor interacción con la gráfica, proveyendo información de sus magnitudes tanto en X como en Y, posibilitando además una exploración más minuciosa del conjunto de datos.



