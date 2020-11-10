Con el propósito de fundamentar la elección de la estructura de Clasificación de publicaciones, realizamos un ejercicio con 5 publicaciones:

1. _A comparison of arthropod abundance and arthropod mediated predation services in urban green spaces_
1. _A comparison of bee communities of Chicago green roofs, parks and prairies_
1. _A Comparison of Social Bee–Plant Networks between Two Urban Areas_
1. _A spatial framework for targeting urban planning for pollinators and people with local stakeholders: A route to healthy, blossoming communities?_
1. _An assessment of bumblebee (Bombus spp) land use and floral preference in UK gardens and allotments cultivated for food_

Veamos un primer ejemplo del Modelo semántico donde ubicamos las publicaciones. Este primer ejercicio de modelo se construye sólo con información presente en los títulos.

Modelo:
![Modelo Títulos](https://github.com/LPC-RoR/EDA/blob/main/Modelo%20Titulos.jpeg)

### Relación de agregación

La primera observación obvia desde el modelo es la necesidad de establecer en él niveles de agregación de información por ejemplo: partiendo de un **arthropod** podemos acceder a **bee** y **bumblebee** que son dos tipos de ellos. O por ejemplo los niveles de agregación **urban areas** -> **urban green spaces** -> **gardens**. Nuestra aplicación debe poder construir estos niveles de agregación en la medida que se realiza el trabajo de clasificación.

Esta es una diferencia significativa respecto al manejo de información de un _buscador de índice invertido_. En un buscador clásico los términos indexados no guardan relación entre sí. Pero ¿por qué esto aporta valor a la estructura?

Se trata de construir con estas relaciones de agregación, grupos de conceptos que pueden ser vistos como _grupos de proximidad semántica_. Estos grupos nos dan acceso a publicaciones cercanas semánticamente sin que para ello medie un proceso de indexación/búsqueda.

### aspectos distinguibles

Actúa como una relación débil, se trata de propiedades o aspectos que son distinguibles en una entidad y que son susceptibles de ser medidos, observados, comparados, etc. Evité premeditadamente la palabra propiedad, porque no se trata sólo de propiedades. Por ejemplo, **floral preference** es un aspecto distinguible de **bee** o de **arthropod**, más bien de una comunidad de ellos, pero no una propiedad de alguna de ellas en particular. Es difícil que **floral preference** sea tratado como una entidad en una publicación específica, pero hay otros donde esto sí puede ocurrir. Por ejemplo con la entidad **healthy, blossoming communities** En este caso es tratado como un concepto, es decir una entidad, pero es probable que en otro, por ejemplo uno que se pregunte que debe satisfacer una comunidad para recibir esta denominación, pueda ser tratada como aspecto distinguible. Tratándose de una publicación científica la diferencia entre uno y otro nace de un criterio práctico, aquellas entidades o conceptos que se medirán, evaluarán, compararán o describirán en base a datos deben ser tratados como aspectos distinguibles. Todo lo demás es una entidad.

> Una segunda revisión del problema me aclara respecto a la diferenciación de _entidad_ y _aspecto distinguible_. En realidad son la misma cosa: toda entidad fue alguna vez sólo un aspecto distinguible, una distinción en alguna publicación científica. Por otro lado, es probable que una entidad pueda ser reformulada o profundizada, en el segundo caso se distinguirán en ella casos que permitirán clasificarla con más detalle sumando algún nivel de agregación, pero también es posible que no sobreviva al ser reformulada, no importa cuanto tiempo se le haya considerado una entidad perfectamente distinguible. Las propiedades de ambas distinciones deben estar unidas en un mismo objeto que llamaremos **concepto**

### Publicación

Una vez modelado el contexto semántico de la publicación, es posible ubicarlo como el punto donde confluyen un conjunto de entidades y aspectos distinguibles.

Si pensamos este ejercicio de modelamiento en un contexto colaborativo aparecen otras consideraciones:

1. Es posible que para dos miembros del equipo haya diferencias en el criterio de clasificación, debe existir un método para mediar y resolver este tipo de contiendas.
1. Si un miembro del equipo está escribiendo una publicación debería poder modelar su título de la misma forma que se hace con los las publicaciones de referencia. Pero su publicación se debe diferenciar de las demás, para que a partir del modelo del título se pueda rápidamente acceder a las publicaciones semánticamente próximas con facilidad.

> Al hacernos cargo del punto `1.`, tras examinar diferentes opciones, llegamos a la conclusión que para privilegiar el trabajo colaborativo es necesario proteger la estructura de sesgos e interpretaciones particulares. Disminuir al máximo la posibilidad de contiendas. Por ello decidimos establecer como norma general, que para el proceso de clarificación de publicaciones sólo se puede usar palabras y frases presentes en la publicación.

### Límite entre lo público y lo privado

Nuestros primeros modelos consideraban una entidad **"Estado del Arte"** perteneciente a un investigador en particular. Donde dicho investigador acopiaba las publicaciones que procesa a lo largo de su trabajo. En la medida que avanzamos en nuestro modelamiento, nuestra intuición a cambiado en forma importante. Hoy imaginamos esta estructura abierta, de uso común a todas las comunidades que puedan sacar provecho de ella. Donde una publicación puede ser inicialmente clasificada por un investigador, hecho que queda registrado adecuadamente, pero toda la comunidad puede, si lo desea complementar dicho trabajo con su propia clasificación. Como impusimos como criterio que este proceso debe ser realizado SOLO utilizando palabras y frases presentes en la publicación, no existe la posibilidad de que una clasificación se oponga a otra en algún sentido.

Si hablamos entonces de alimentar una gran estructura comunitaria, la idea original de la entidad **"Estado del Arte"** debe ser revisada. El proceso de clasificación según lo planteamos nos proporcionará dos resultados concretos:

1. La publicación quedará relacionada con un conjunto de **conceptos** que la ubicará semánticamente en un lugar de la estructura. Esta estructura conceptual es dinámica, toda la comunidad podrá profundizarla en el tiempo.
1. La publicación quedará relacionada con una lista de frases, presentes en ella, que graficaran de manera más precisa las ideas centrales que plantea.

Todo lo anterior es público, y está compuesto por información de las publicaciones, es decir, libre de interpretaciones y de errores producidos a partir de ellas. Ahora si nos planteamos el trabajo de un investigador con una publicación en preparación y las necesidades que debe resolver a partir de su relación con este estructura concluimos lo siguiente:

1. No es necesario contar con una entidad "Estado del Arte" propia de un investigador, sin embargo es necesario que la estructura común salvaguarde el trabajo del investigador y lo diferencie adecuadamente del trabajo de otros.
1. El investigador podrá calificar una publicación usando para ello criterios entregados por la plataforma, el conjunto de estas calificaciones será público.
1. Las frases seleccionadas por el investigador (que son públicas) pueden ser categorizadas por él en carpetas identificadas con "ideas" que dichas frases refuerzan o discuten. Cada investigador (equipo/comunidad) tendrá un conjunto de carpetas que le pertenecen en una forma _semi pública_, pues son visibles para todo el mundo, pueden recibir aportes de otros investigadores (con la aprobación del propietario), compartidas, incluso fusionadas con otras carpetas. podemos imaginar un investigador que, en la medida que clasifica publicaciones, agrupa las frases seleccionadas en carpetas nombradas con los _temas_ que tratará en su publicación, es decir, ya pensando en la redacción. Y con posterioridad, cuando esté en el proceso de redacción, contará con una colección de citas por cada tema que podrá seleccionar y usar mientras redacta su publicación.
1. Las frases categorizadas en el proceso del punto anterior podrán ser evaluadas por el investigador por su relevancia. por ejemplo, {fuerte, confusa, débil}, habrá que definir el criterio. La tecnología actual, específicamente SHA1 permite que frases citadas en carpetas distintas, propiedad de distintos investigadores puedan mostrar su calificación acumulada.
1. El punto de contacto del investigador con la estructura que subyace no es entonces una entidad "Estado del Arte" que le pertenece, sino simplemente, su publicación en construcción. En el tiempo, un investigador podrá ver a través de sus publicaciones los correspondientes estados del arte asociados a ellas. 
1. El manejo de la temporalidad de la estructura es un tema interesante, sobre todo considerando el trabajo colaborativo sobre ella. Este punto está lleno de posibilidades por explorar, por ejemplo: ¿podrá está plataforma entregarme una línea de tiempo de un contexto semántico en particular cuyos hitos sean las frases calificadas como "fuertes" que vayan apareciendo (novedades) en el tiempo?

### Manejo de la temporalidad

En una estructura que evoluciona en el tiempo, el manejo de la temporalidad en relevante. Algunos puntos que se deben garantizar son:

1. Cada **concepto** y **frase** incorporados a la estructura queda marcada con el día y hora de su inclusión. De esta forma, al ingresar a una publicación antigua, podré mirando a través de ella, ver el que era el estado del arte cuando se escribió. Obviamente esto será posible sólo para publicación que se trabajaron sobre la plataforma.
1. Como la clasificación se realiza con palabras/frases textuales sacadas de la publicación, no hay necesidad de **modificar**
1. En el caso de que una frase aparezca en distintas publicaciones como _aporte_, es decir no es referencia a otra publicación, será importante que las frases se ordenen según la fecha de publicación para distinguir su primera aparición registrable hasta el minuto.
1. SOLO se podrá borrar una frase, si la borra quien la creo y si no es referenciada por alguien y no ha sido calificada por otro investigador. Si en el tiempo su uso se vuelve obsoleto por alguna razón se podrá marcar para que se considere en esa categoría. Hay que ver cuando y por qué razones esto podría ser necesario.
1. Un tema relevante en la temporalidad de la estructura es: ¿Qué pasa con las publicaciones que se declararon no atingentes por un investigador? Es importante registrarlas porque en un segundo proceso el investigador querría NO volverlas a procesar, pero también es probable que en otro momento del tiempo algunas de esas publicaciones sean de interés para él o para otro investigador. La forma en la que se regula el reproceso de estas publicaciones y sus razones deben ser definidas.