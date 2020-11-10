_(puede que los términos usados en algunas identidades deban ser corregidos)_

Los modelos presentados son una simplificación del modelo ER (entidad-relación), los criterios utilizados para modelar se explican en el siguiente link: [Modelos](https://github.com/LPC-RoR/EDA/wiki/Modelamiento-tablas)

## Repositorio de publicaciones científicas

Si imaginamos el Modelo de Datos de una base de datos que contienen todas las publicaciones científicas sería como el siguiente:

![Modelo de Datos Paper](https://github.com/LPC-RoR/EDA/blob/main/paper.jpeg)

En este modelo las **Instituciones** habilitadas para generar identificadores _DOI_, realizan una especie de **registro** al asignarle un identificador **doi** a la **publicación**. Esta relación más la relación de **autoría**, en la cual la **publicación** se relaciona con uno o más **investigadores** que se identifican de manera única con su identificador _ORCID_, determinan las relaciones que definen el _origen_ de la _publicación_.

Los repositorios actuales además de cubrir esta información y de permitir subir la publicación obviamente, almacenan información de las **consultas** a la _publicación_ y las **citas** que la referencian. Información relevante para dimensionar el impacto de la publicación.

Los aspectos que no están cubiertos en este modelo son:

* Los **datos** de la publicación. Responsabilidad que al parecer se le asigna a la institución a la que pertenece el investigador.
* La construcción del **Estado del Arte** en este esquema pareciera no tener importancia pero, es un tema que tiene un impacto feroz en la productividad
* Trabajo colaborativo. 

## Los Datos 

Los **Datos** no son sólo los datos. Si lo que se desea es garantizar que los resultados se puedan reproducir en otro lugar. Los datos deben ir acompañados de _Consideraciones Metodológicas y Técnicas_. Aspectos como el muestreo, la preparación de las muestras, los instrumentos utilizados para medir, herramientas estadísticas y otros aspectos específicos pueden ser relevantes para cumplir con un estándar adecuado.

No tiene sentido asumir que los datos pudieran ser utilizados para otros fines por otros investigadores, razón por la cual tampoco tiene sentido suponer que cada investigador alimenta un modelo de datos que pudiera consultar en algún minuto con otro propósito. En consecuencia cada set de datos es útil sólo en el contexto de la publicación específica.

Nuestra propuesta preliminar para un registro adecuado de datos es la siguiente:

![Datos](https://github.com/LPC-RoR/EDA/blob/main/datos.jpeg)

Un repositorio con este modelo de datos abre muchas posibilidades!

Primero y más importante: nos abre la posibilidad de plantearnos un trabajo colaborativo en torno a los datos. Si este repositorio nos permitiera _trabajar con una publicación en preparación_ podríamos congregar el trabajo de los distintos autores de la publicación dedicados a distintas tareas o incluso contribuyendo a una misma tarea. Veamos el detalle.

1. En este modelo, una **publicación** se relaciona en primera instancia con uno o más **set de muestras**. La primera actividad luego de crear el repositorio de datos para una publicación específica será caracterizar dichos conjuntos y por supuesto ingresar el detalle de las **muestras** que lo conforman. En este punto ya es posible imaginar por ejemplo, que otro autor trabaja paralelamente en la _caracterización de las **Mediciones/Evaluaciones**_.
1. El **proceso de muestras** es la relación que formaliza la aplicación de una **Medicion/Evaluación** a un **set de muestras**. Este proceso genera las tablas de **resultado** con los **datos** generados del procesamiento de las muestras. Estas tablas es lo que comúnmente entendemos por **datos**.
1. Para una adecuada interpretación de dichos datos se aplican uno o más **test estadísticos**, relación que se formaliza a través de la tabla **aplicación**. Este proceso genera como resultado, la **representación** de los distintos test, la cual pueden ser gráficos o diagramas. Y lo más importante: las **conclusiones**.

Si diseñamos este repositorio **para facilitar la gestión de este proceso**, no sólo como destino final de los datos, estaremos garantizando que el repositorio de datos tenga la información suficiente para garantizar el estándar de los mismos, pero además podríamos estar entregando una herramienta útil para transformar este proceso en los aspectos que deben ser referenciados en la _publicación_ y hacer todo esto en forma colaborativa.

## El estado del Arte

Toda **publicación** ocurre en un lugar específico del conocimiento, en un **estado del arte**. Y es que alguien que desea aportar al conocimiento en algún frente en particular _debe por lo menos conocer su estado del arte_. Pero la ejecución de dicho ejercicio está lejos de ser trivial.

Si consideramos que: una disciplina en particular tiene muchos _frentes de investigación_, que las _publicaciones_ relativas a uno cualquiera de esos frentes están repartidas en repositorios que no conversan entre sí (muchos de ellos con un costo asociado), que los motores de búsqueda en dichos repositorios otorgan distinta relevancia a los _términos_ que usamos para orientar nuestra búsqueda en ellos, que entre ellos hay diferencias editoriales y que en algunas disciplinas el volumen de información excede la capacidad de una persona, incluso la de un grupo de personas, es fácil concluir que se trata de un ejercicio que afecta significativamente la productividad y que incluso puede llegar a constituir un obstáculo, una barrera de acceso para abordar ciertos temas interdisciplinarios o de desarrollo incipiente.

Es en este tipo de problemas donde el mundo colaborativo logra sus aportes más significativos. Modelo propuesto:

![EDA](https://github.com/LPC-RoR/EDA/blob/main/eda.jpeg)

Para contextualizar el modelo, teoricemos:

¿Qué es un Estado del Arte?

Cada disciplina tiene diversos frentes de investigación. Como cada uno de estos frentes es una fuente de publicaciones, asumimos que debieran haber al menos tantos "Estados del Arte" como "frentes de investigación". Una pregunta interesante es ¿Si un frente de investigación cuenta con más de una interpretación y por lo tanto con una comunidad independiente que trabaja según esa interpretación es necesario contar con un Estado del Arte diferenciado? Uno quisiera decir que no y conservar el frente semántico que da sentido a los problemas tratados, pero en la práctica no es posible garantizar que así sea.

En términos de datos, podríamos decir que un **Estado del Arte** si bien está definido por un _nombre que contextualiza un frente de investigación_, puede ser caracterizado por una serie de **Afirmaciones** en las cuales se está trabajando. Estas _afirmaciones_ pueden tener referencias en trabajos anteriores propios o de otros autores o pueden ser completamente novedosas. Estas últimas serían aquellas con las cuales se quiere aportar, las que deben ser incluidas al momento de trabajar en la construcción del "Estado del Arte" porque es posible que resulten no ser tan novedosas. Es probable también que al desarrollar el levantamiento de un "Estado del Arte" particular encontremos otras afirmaciones que no habíamos considerado.

Complementariamente, una publicación puede ser un aporte en sentido metodológico, es decir, su contribución no ocurre en cuanto a lo _que se puede decir_ del problema central, sino respecto a las herramientas y métodos con los que puede ser abordado el problema.

1. Nuestro primer paso sería entonces, bautizar nuestro "Estado del Arte" con un nombre que contextualice adecuadamente el lugar donde ocurre. Es probable que este nombre ya esté definido por la comunidad.
1. Luego debemos caracterizarlo definiendo las _afirmaciones_ sobre las cuales trabaja.
1. Finalmente, debemos caracterizar las metodologías con las cuales se aborda dicho frente.

Ahora, ¿como alimentamos (llenamos de información) un "Estado del Arte"?

Las publicaciones que busco, aquellas que aportan al "Estado del Arte" en el que trabajo, están repartidos en diversos repositorios, cada repositorio contará con herramientas particulares para su búsqueda y manejo, y podremos en mayor o menor medida referenciarlos desde nuestro repositorio. Algunas plataformas nos permitirán bajar información de las publicaciones para decidir si deseamos consultarla o no, otras plataformas serán menos interactivas obligando a un trabajo mas laborioso. Como quiera que esto ocurra nuestra plataforma debiera garantizar lo siguiente:

* A través de los mecanismos de búsqueda que los repositorios tengan, cargar colecciones de publicaciones para revisar en nuestra plataforma. Este primer paso debe ser lo más automatizado posible y no debe contener criterios de revisión o selección. Es importante que este proceso este diferenciado del proceso de revisión. Las funciones de relevancia de los buscadores de los repositorios cambian en el tiempo, la única forma de saber cuantas publicaciones nuevas encuentro en cada ejercicio es guardar una fotografía de lo que ya he encontrado, aunque aun no lo haya procesado. Esto es muy útil pues estos procesos pueden ser muy largos, por ejemplo la duración de una tesis.
* Una vez procesados los repositorios, debemos clasificar. Para ello debemos contar con una plataforma que nos presente, una a una las publicaciones cargadas y nos entregue las opciones para clasificar al menos según los siguientes criterios:

1. si son atingentes al "Estado del Arte" que trabajamos o no. NO debemos borrar los registros de las publicaciones no atingentes, debemos marcarlos como _no atingente_. Como es probable que en futuros procesos me aparezca nuevamente porque es alcanzable por los _términos_ que uso para buscar. Será bueno que inmediatamente sea reconocido y descartado de las publicaciones a clasificar.
2. si la clasificación la realicé leyendo la publicación completa, con la lectura del _abstract_ o con la lectura del título solamente.
3. en las publicaciones seleccionadas, la plataforma nos permitirá clasificarlas definiendo cuales de las **afirmaciones** es respaldada o refutada por la publicación. Si aporta con una **afirmación** nueva, me permitirá definirla y relacionarlo con ella.
4. en el mismo proceso anterior podré clasificar la publicación metodológicamente.

* Si pasa mucho tiempo mientras clasifico las publicaciones cargadas, puedo volver a procesar los repositorios y agregar publicaciones nuevas, los cuales se agregarán a la lista anterior. Cada vez que proceso los repositorios, el "Estado del Arte" cambia su **fecha de última carga** y una vez terminada la revisión cambiará la **fecha de última actualización** tomando como fecha la de la última carga. Al momento de relacionar la publicación en construcción con el Estado del Arte, la publicación tomará **la fecha de última actualización** del "Estado de Arte". Esto me permitirá seguir alimentando la misma estructura para usarlo como referencia de futuras publicaciones, esto simplificará mi trabajo pues en cada ocasión sólo deberé procesar las publicaciones nuevas. Complementariamente podré ver con claridad si al momento de describir la _publicación_ había considerado o no cierta publicación como referencia en mi del estado del arte.

Es interesante el punto anterior, pues el repositorio no se maneja con la fecha de las publicaciones sino con sus fechas de _carga_ y _proceso_. Esto es porque, puede que encuentre en la siguiente búsqueda un nuevo paper con fecha anterior a mi última actualización que por supuesto debe ser incluido. El único impedimento para agregar una nueva publicación a mi repositorio es que ya se haya cargado antes.

## Trabajo Colaborativo

Tanto el modelo para el repositorio de **Datos** como el del **Estado del Arte**, están pensados para posibilitar el trabajo colaborativo. En el caso del repositorio de Datos nos referimos al trabajo del conjunto de autores y sus colaboradores, es decir al trabajo en torno a una publicación en particular. Pero en el caso del repositorio de "Estados del Arte" esto cobra otra dimensión, se pueden formar comunidades donde cada investigador o grupo de investigación aporte al proceso de un Estado del Arte del cual todos pueden hacer uso. Es decir un "Estado del Arte" puede ser actualizado por una comunidad de investigadores y grupos de investigación para beneficio de todos.

Ambos repositorios pueden estar en una misma plataforma y contar con herramientas que faciliten la redacción y diagramación de la publicación, siendo _su construcción_ el resultado final de ambas gestiones. Si contáramos con una plataforma de esta profundidad, las publicaciones quedarían inmediatamente relacionados con un estado del arte y más profundamente caracterizado por las afirmaciones sobre las cual éste trabaja y aporta. Sin duda para un usuario externo que busca información sería mucho más simple llegar a la información que necesita y mantenerse actualizado. Bastaría con suscribirse a los Estados del Arte que desea seguir, incluso podría priorizar las afirmaciones sobre las que le interesa trabajar.

## El proyecto

Una vez revisado lo anterior, las posibilidades son muchas: me inclino a pensar un proyecto en etapas, que inicie con la construcción de un repositorio de **Datos**, que en una segunda etapa se complemente con un repositorios de **Estados del Arte**. y que ambos den origen una plataforma que finalmente contenga las **publicaciones** que ayudo a construir.

Respecto al gobierno de una plataforma como la propuesta, me parece que lo natural sería plantearlo como una comunidad, este aspecto es fundamental para garantizar el desarrollo futuro de la plataforma. Si es o no _open source_ dependerá de los financiamientos que podamos obtener, o dicho de otra forma, de la necesidad que tengamos de pararnos como negocio.

Una pregunta importante es si se tratará de una plataforma pagada, me refiero a si los investigadores deberán pagar para ser publicados, creo que lo ideal sería que no, pero de vernos obligados a cobrar me parece que sería un gran aporte que los investigadores recibieran una parte del dinero que se pagó por sus publicaciones, es decir, verlos como asociados.
