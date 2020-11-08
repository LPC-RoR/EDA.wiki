### Repositorios de Publicaciones Científicas

Hay muchos repositorios de publicaciones científicas. Básicamente se trata de plataformas que funcionan como una revista de publicaciónes científicas: tiene criterios de aceptación que velan por la calidad de las publicaciones contenidas, luego existe un proceso de aceptación, que incluye un proceso de revisión y todos los aspectos formales relacionados.

En cuanto a la tecnología, se trata básicamente de un _repositorio_, esto es una tecnología que permite almacenar archivos de formatos variados, a los que se puede acceder vía una _url_ única. Esto complementado con un motor de búsqueda, clásicamente uno de índice invertido (estilo google).

Cada repositorio usa una tecnología diferente para asignar la _url_ de acceso, esto genera un problema de unicidad: si una publización es cambiada de repositorio (servidor), su url de acceso cambiará desactualizando los links que acceden al recurso. Para resolver este problema, las publicaciones son registradas por instituciones facultadas para entregar un identificador único _DOI_. (Digital Object Identifier). Pero esta solución resuelve una parte menor del problema.

Uno pudiera pensar que la disponibilidad masiva de publicaciones científicas en formato digital debiera simplificar el acceso a la información al punto de garantizar que un _investigador estará siempre actualizado_ respecto a los frentes de investigación en los cuales trabaja. Pero, si bien un motor de búsqueda sin duda facilita el acceso a volúmenes de información considerable con cierta facilidad, esta lejos de poder garantizar algún estándar. En este punto podemos distinguir dos estándares distintos:

* Un usuario que busca información de un tema en particular con el fín de mantenerse informado.
* Un investigador que necesita conocer el "Estado del Arte" de algún frente de investigación con el fin de fundar una futura publicación científica que está preparando.

### Estado de Arte

Un requisito base para poder publicar es conocer con antelación el _estado del arte_ del tema en el cual se publicará. Lo cual no es otra cosa que la aspiración (o pretención) del invertigador de _conocer todo lo que se ha escrito hasta el momento de ese tema en particular_.

Si nuestro deseo es acceder al conjunto de TODO lo que se ha publicado de un tema en particular. Un primer obstáculo es que dicho conjunto estará repartido en distintos repositorios, algunos de ellos en idiomas distintos al ingles. (Dependiendo del volúmen de datos, deberemos considerar el costo de acceder a las publicaciones como una barrera).

Pero este no es el único obstáculo. Cada uno de estos repositorios cuenta con un motor de búsqueda que ha sido parametrizado en forma particular ¿pero por qué esto podría ser un problema?

Un buscador de índice invertido es un mecanismo de búsqueda a través de palabras clave, las que determinan la relevancia (orden) en el cual recibimos la información encontrada bajo ese criterio. Uno podría pensar que esto se resuelve conservando el "conjunto de palabras claves" usado para buscar, mejorarlo en el tiempo y siempre usar el mismo. Pero no. En la mayoría de las publicaciones el autor tiene la posibilidad de clasificar su publicación definiendo un conjunto de palabras clave que facilitan el acceso a la publicación. Dos autores que escriben acerca de un mismo tema, entregarán palabras claves diferentes y esto podría provocar que publicaciones acerca de un mismo tema no estén proximas en la relevancia asignada por el repositorio, pero es más complejo aún. Cada repositorio otorga distinta relevancia a términos específicos, inclusov puede definir que ciertos términos funcionen como _sinónimos_. Por ejemplo, en un repositorio, dado los temas que maneja, decide que su buscador asuma que cada persona que busca por la palabra clave "comunidad" la busqueda se amplie utiliando como sinónimo la palabra clave "organización". Los resultados en dicho repositorio utilizando el mismo conjunto de palabras clave puede tener una orientación semántica muy diferente a los resultados en otro repositorio.

En resúmen, el ejercicio de búsqueda resulta ser una iteracion de búsquedas, cuyo resultado como mayor o menor precisión entrega lo buscado. Pero, sin nunca tener la certeza de que hemos podido acceder a todo lo que necesitamos.

Por otro lado, dada la naturaleza del resultado de la búsqueda, resulta muy difícil procesar listas grandes, sobre todo porque no se trata de una lista **procesable**, en la cual podamos **marcar** lo ya revisado y seguir con lo pendiente en jornadas de trabajo sucesivas. Ni hablar de facilidades para trabajar en equipo en la construcción de un Estado del Arte.

Por último lo más grave, el trabajo realizado para construir en "Estado del Arte" para fundar una publicación no se conserva como un recurso que pueda solo actualizarse en el tiempo, obligando al investigador a re-procesar muchas de las publicaciones por segunda vez.

Todas estas complicaciones nos hacen pensar que "quizá" un buscador de índice invertido no sea la mejor solución para manejar una colección de publicaciones científicas.