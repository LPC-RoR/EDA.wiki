### Repositorios de Publicaciones Científicas

Hay muchos repositorios de publicaciones científicas. Básicamente se trata de plataformas que funcionan como una revista: tienen **criterios de aceptación** que velan por la calidad de las publicaciones contenidas, luego cuentan con un proceso de aceptación, que incluye revisión y todos los aspectos formales relacionados.

En cuanto a la tecnología, se trata básicamente de un **repositorio**, (_fedora commons_ por ejemplo) complementado con un motor de búsqueda, (_Solr_ por ejemplo). Un **repositorio** es una tecnología que permite **almacenar archivos de formatos variados**, a los que se puede acceder vía una **_url_ única**. Un **motor de búsqueda**, clásicamente uno de índice invertido (estilo google), es la tecnología que permite acceder a un conjunto de elementos del repositorio basado en **palabras clave** que determinan la _relevancia_ (orden) en la que los elementos encontrados se presentan. Siempre de mayor a menor relevancia.

Cada repositorio tiene una forma diferente de construir la _url_ de acceso, esto genera un problema de unicidad: si una publicación es cambiada de repositorio (servidor), su url de acceso cambiará desactualizando los links al recurso. Para resolver este problema, las publicaciones son registradas por instituciones facultadas para entregar un identificador único **_DOI_**. (_Digital Object Identifier_). Pero ésta solución resuelve una parte menor del problema.

Uno pudiera pensar que la disponibilidad masiva de publicaciones científicas en formato digital debiera simplificar el acceso a la información al punto de garantizar que un **_investigador estará siempre actualizado_** respecto a los frentes de investigación en los cuales trabaja. Pero, si bien un motor de búsqueda sin duda facilita el acceso a volúmenes de información considerable, está lejos de poder garantizar que toda la información se alcanzará para una búsqueda específica. En este punto podemos distinguir dos propósitos distintos:

* Un usuario que busca información de un tema en particular con el fin de mantenerse informado.
* Un investigador que necesita conocer el "Estado del Arte" de algún frente de investigación con el fin de fundar desde ahí una futura publicación científica.

### Estado de Arte

Un requisito base para poder publicar es conocer con antelación el _estado del arte_ del tema en el cual se publicará. Lo cual no es otra cosa que la aspiración (o pretensión) del investigador de _conocer todo lo que se ha escrito hasta el momento de ese tema en particular._

Si nuestro deseo es acceder a TODO lo que se ha publicado de un tema en particular. Un primer obstáculo es que dicho conjunto estará repartido en distintos repositorios, algunos de ellos en idiomas distintos al ingles. (Dependiendo del volumen de datos, deberemos considerar el costo de acceder a las publicaciones como otra barrera).

Pero este no es el único obstáculo. Cada uno de estos repositorios cuenta con un motor de búsqueda que ha sido parametrizado en forma particular ¿pero por qué esto podría ser un problema?

Un buscador de índice invertido es un mecanismo de búsqueda a través de palabras clave, las que determinan la relevancia (orden) en el cual recibimos la información encontrada bajo ese criterio. Uno podría pensar que un buen manejo de esta estructura es almacenar el "conjunto de palabras claves" usado para buscar, mejorarlo en el tiempo y siempre usar el mismo, pero no. En la mayoría de las publicaciones el autor clasifica su publicación definiendo un conjunto de palabras clave que facilitan su acceso en una búsqueda. Dos autores que escriben acerca de un mismo tema, entregarán palabras claves diferentes y esto podría provocar que publicaciones acerca de un mismo tema no estén próximas en la relevancia asignada por el repositorio, pero es más complejo aún. Cada repositorio otorga distinta relevancia a términos específicos, incluso puede definir que ciertos términos funcionen como _sinónimos_. Por ejemplo, en un repositorio, dado los temas que maneja, se determina que su buscador asuma que cada búsqueda por la palabra clave "comunidad" se amplíe utilizando como sinónimo la palabra clave "organización". Los resultados en dicho repositorio utilizando esa palabra clave tendrán una orientación semántica muy diferente a los resultados en otro repositorio que no tenga esa parametrización.

El ejemplo más trágico de todos es cuando buscamos publicaciones con palabras cuya semántica es compuesta, por ejemplo al buscar trabajos acerca de "comunidades planta-abeja", es decir, cuando apuntamos a la _relación de dos conceptos_. Es muy probable que un número significativo de publicaciones que nos interesa obtener queden relevadas a un lugar muy distante porque el motor no logra diferenciar ese contexto semántico de los de cada palabra por separado. Para resolver este problema muchos recomiendan que el investigador averigüe con anticipación los distintos contextos semánticos que los términos usados puedan tener. Esta es una mala solución, básicamente porque tendrá que realizar una investigación distinta para cada repositorio usado, pues en cada uno de ellos la ambigüedad de los términos tendrá un distinto alcance, y además porque al momento de elegir las _palabras clave_ no sabrá como su investigación previa deberá afectara su selección.

En resumen, el ejercicio de búsqueda resulta ser una iteración de búsquedas, cuyos resultados con mayor o menor precisión entregan lo buscado. Pero, sin nunca tener la certeza de que hemos podido acceder a todo lo que se ha escrito en ese momento.

Por otro lado, dada la naturaleza del resultado de la búsqueda, resulta muy difícil trabajar con listas grandes de publicaciones, sobre todo porque no se trata de una lista **procesable**, en la cual podamos **marcar** lo ya revisado y seguir con lo pendiente en jornadas de trabajo sucesivas. Ni hablar de facilidades para trabajar en equipo.

Por último lo que me parece más grave, el trabajo realizado para construir un "Estado del Arte" previo a una publicación, no se conserva como un recurso que pueda actualizarse en el tiempo, obligando al investigador a re-procesar las publicaciones muchas veces, cada vez que necesita construir un Estado de Arte.

Concluimos al finalizar nuestra primera versión del modelo integrado que las publicaciones NO debieran ser SOLO ser accesibles a través de la estructura de índices de un buscador. Necesitamos una estructura que nos de mayores garantías de acceso y que nos permita administrar colecciones de publicaciones.

### Colecciones Particulares vs Colecciones Públicas

Quizá lo que estamos planteando nos lleve a reformular lo que debe ser un **repositorio de publicaciones científicas**. Probablemente tan solo debemos explorar un segundo tipo de repositorio. Uno donde un _investigador_ pueda generar y mantener en el tiempo una **Colección Particular** (propia) de publicaciones. **Su colección de publicaciones**, aquellas que componen el **Estado del Arte** particular sobre el cual sus publicaciones se fundarán.

Pero una vez situados en la posibilidad de que estas colecciones existan, es fácil preguntarnos si no sería una mejor opción que estas colecciones sean trabajadas y mantenidas por un **grupo de investigadores**, quienes trabajando colaborativamente mantienen la estructura para beneficio de todos. Y si vamos aún más lejos, quizá lo que debemos plantearnos en la posibilidad de que estas estructuras sean abiertas y públicas, es decir que cualquiera pueda colaborar en su construcción y pueda también utilizarlas para fundar sus publicaciones.

### Ciclo de Vida de una Publicación

La construcción de un **Estado del Arte** es, si usamos como contexto el ciclo de vida de una publicación, el inicio del ciclo. Para poder escribir acerca de algo o diseñar un proyecto científico lo primero que debemos saber es lo que se sabe al respecto.

Esta observación es importante, pues las herramientas con las que cuente este repositorio deben ser las que facilitan en mayor medida, la participación del repositorio en la construcción de la publicación.

Si pensamos que los **Estado del Arte** serán estructuras que mejorarán en el tiempo, y que las publicaciones que un investigador realice se fundarán en dicha estructura única, una pregunta importante es: ¿Cómo puedo **marcar** las publicaciones que contenía mi _estado del arte_ al momento de _escribir_ mi publicación? Esto me permitiría evaluar **cuanto ha cambiado el estado del arte entre dos de mis publicaciones sucesivas** Esta es una posibilidad imposible de lograr hoy sin un trabajo feroz, para un repositorio de este tipo esta es una tarea fácil de implementar.

Todo lo anterior se resume en un punto muy relevante: Si construimos un repositorio de "Estados del Arte", en este repositorio podremos además definir **publicaciones en construcción**, en las que podremos almacenar información proveniente de "Estado del Arte" sobre el cual se está trabajando.

Siguiendo con el ciclo de vida. Si ya contamos con una **publicación en construcción**, podremos complementar esta estructura con información relativa a los **Datos** de la publicación. Estructura que debe contener las colecciones de muestras que se utilizaran, los datos generados, los test aplicados, las representaciones, incluso las conclusiones.

En un último paso del ciclo, el repositorio podrá contar con el documento final de la publicación, una vez concluido. Al que se le podrá agregar la información propia de la formalización de su publicación: DOI, revista, etc. El repositorio será entonces una plataforma de apoyo a todo el ciclo de creación de una publicación.

Esto en términos generales es la profundidad del proyecto que realizaremos