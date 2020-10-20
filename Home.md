## EDA

Si imaginamos el Modelo de Datos de una base de datos que contienen todas las publicaciones científicas sería como el siguiente:

![Modelo de Datos Paper](https://github.com/LPC-RoR/EDA/blob/main/paper.jpeg)

En este modelo las _Instituciones_ habilitadas para generar identificadores _DOI_, realizan una especie de _registro_ al asignarle un identificador al _paper_. Esta relación más la relación de _autoría_, en la cual el _paper_ se relaciona con uno o más _investigadores_ que se identifican de manera única con su identificador _ORCID_, determinan las relaciones que definen el _origen_ del _paper_.

Los repositorios actuales además de cubrir esta información y de permitir subir el paper obviamente, almacenan información de las consultas al _paper_ y las citas. Información relevante para dimensionar el impacto de la publicación.

Los aspectos que no están cubiertos son:

* Los datos generados por el trabajo. Responsabilidad que al parecer se le asigna a la institución.
* El _Estado del Arte_, en este esquema pareciera no tener importancia pero es un tema que tiene un impacto feroz en la productividad
* Trabajo colaborativo. 

## Los Datos (puede que los términos usados en algunas identidades deban ser corregidos)

Los Datos no son sólo los datos. Si lo que se desea es garantizar que los resultados se puedan reproducir en otro lugar. Los datos deben ir acompañados de _Consideraciones Metodológicas y Técnicas_. Aspectos como el muestreo, la preparación de las muestras, los instrumentos utilizados para medir, herramientas estadísticas y otros aspectos específicos pueden ser relevantes para cumplir con un estándar adecuado.

No tiene sentido asumir que los datos pudieran ser utilizados para otros fines por otros investigadores, razón por la cual tampoco tiene sentido suponer que cada investigador alimenta un modelo de datos que pudiera consultar en algún minuto con otro propósito. Es decir que cada set de datos es útil sólo en el contexto de la publicación específica.

Nuestra propuesta preliminar para un registro adecuado de datos es la siguiente:
![Datos](https://github.com/LPC-RoR/EDA/blob/main/datos.jpeg)

Un repositorio con este modelo de datos abre muchas posibilidades!

Primero y más importante: nos abre la posibilidad de plantearnos un trabajo colaborativo en torno a los datos. Si este repositorio nos permitiera _trabajar con un paper en preparación_ podríamos congregar en él el trabajo de los distintos autores del paper dedicados a distintas tareas o incluso contribuyendo a una misma tarea. Veamos el detalle.

1. En este modelo, un _paper_ se relaciona en primera instancia con uno o más _set de muestras_. El primer ejercicio propuesto es caracterizar dichos conjuntos y por supuesto ingresar el detalle de las mismas.
1. Es posible imaginar que paralelamente, otro autor pueda estar trabajando en las _Mediciones/Evaluaciones_ a las cuales se someterán estos distintos _set de muestras_. El _proceso de muestras_ es la relación que formaliza la aplicación de una _Medicion/Evaluación_ a un _set de muestras_. Este proceso genera las tablas de _resultado_ con sus _datos_ específicos.
1. Para una adecuada interpretación de dichos datos se aplican uno o más _test estadísticos_, relación que se formaliza a través de la _aplicación_. Este proceso genera como resultado, la representación de los distintos test, la cual pueden ser gráficos o diagramas. Y lo más importante: las _conclusiones_.

Si diseñamos este repositorio para facilitar la gestión de este proceso, no sólo como destino final del proceso, estaremos garantizando que el repositorio de datos tenga la información suficiente para garantizar el estándar de los mismos, pero además podríamos estar entregando una herramienta útil para transformar este proceso en los aspectos que deben ser referenciados en el _paper_ y hacer todo esto en forma colaborativa.

## El estado del Arte

Todo _paper_ ocurre en un lugar específico del conocimiento, lo que comúnmente llamamos el _estado del arte_. Y es que alguien que desea aportar al conocimiento en algún área en particular _debe por lo menos conocer el estado del arte_. Pero no es tan trivial la ejecución de dicho ejercicio.

Si consideramos que una disciplina en particular tiene muchos frentes de investigación, que los _papers_ relativos a uno cualquiera de ellos están repartidos en repositorios que no conversan entre sí (muchos de ellos con un costo asociado), que los métodos de búsqueda en dichos repositorios otorgan distinta relevancia a los _términos_ que usamos para orientar nuestra búsqueda en ellos, que entre ellos hay diferencias editoriales y que en algunas disciplinas el volumen de información excede la capacidad de una persona, incluso la de un grupo de personas, es fácil concluir que se trata de un ejercicio que afecta significativamente la productividad y que incluso puede llegar a constituir un obstáculo, una barrera de acceso para abordar ciertos temas.

Es en este tipo de problemas donde el mundo colaborativo logra sus aportes más significativos. Miremos que modelo podríamos proponer:

![EDA](https://github.com/LPC-RoR/EDA/blob/main/eda.jpeg)

¿Qué es un Estado del Arte?

Cada disciplina tiene diversos frentes de investigación. Como cada uno de esos frentes es una fuente de publicaciones, asumimos que debieran haber al menos tantos Estados del Arte como frentes de investigación. Una pregunta interesante es ¿Si un frente de investigación cuenta con más de una interpretación y por lo tanto con una comunidad independiente que trabaja según esa interpretación es necesario contar con un Estado del Arte diferenciado?

Uno quisiera decir que no y conservar el frente semántico que da sentido a los problemas tratados, pero en la práctica no es posible garantizar que así sea.

En términos de datos, podríamos decir que un _Estado del Arte_ si bien está definido por un nombre que contextualiza un frente de investigación, puede ser caracterizado por una serie de _Afirmaciones_ en las cuales se está trabajando. Estas afirmaciones pueden tener referencias en trabajos anteriores propios o de otros autores o pueden ser completamente novedosas. Estas últimas serían aquellas con las cuales se quiere aportar. Estas últimas deben ser incluidas al momento de trabajar en la construcción de un Estado del Arte porque es un posible resultado del trabajo que resulten no ser tan novedosas. Es probable también que al desarrollar el levantamiento de un Estado del Arte particular encontremos otras afirmaciones que no habíamos considerado.

Complementariamente, un paper puede ser un aporte en sentido metodológico, es decir, su contribución no ocurre en cuanto a lo _que se puede decir_ del problema central, sino respecto a las herramientas y métodos con los que puede ser abordado el problema.

1. Nuestro primer paso sería entonces, bautizar nuestro Estado del arte con un nombre que contextualice adecuadamente el lugar donde ocurre. Es probable que este nombre ya esté definido por la comunidad.
1. Luego debemos caracterizarlo definiendo las _afirmaciones_ sobre las cuales estamos trabajando.
1. Finalmente, debemos caracterizar las metodologías con las cuales se trabaja dicho frente.

Ahora, como alimentamos un Estado del Arte.

Los papers relacionados con el Estado del Arte están repartidos en diversos repositorios, cada repositorio contará con distintas herramientas y podremos en mayor o menor referenciar el paper. Algunas plataformas nos permitirán bajar cierta información del paper para decidir si deseamos consultarlo o no y otras plataformas serán menos interactivas obligando a un trabajo mas laborioso. Como quiera que esto ocurra la plataforma debiera garantizar lo siguiente:

* A través de los mecanismos de búsqueda que los repositorios tengan, obtener colecciones de papers para revisar. Este primer paso debe ser lo más automatizado posible y no contempla revisión alguna. Es importante que este proceso este diferenciado del proceso de revisión. Las funciones de relevancia de los buscadores de los repositorios cambian en el tiempo, la única forma de saber cuantas publicaciones nuevas encuentro en cada ejercicio es guardar una fotografía de lo que ya he encontrado, aunque aun no lo haya procesado. Esto es muy útil pues estos procesos pueden ser muy largos, por ejemplo una tesis.
* Una vez procesados los repositorios, debemos clasificar. Para ello debemos contar con una plataforma que nos presente, uno a uno los papers procesados y nos entregue las opciones para clasificar. En cada paper, debemos especificar lo siguiente:

1. si son atingentes al Estado del Arte que trabajamos o no. NO debemos borrar los registros de los papers no atingentes, debemos marcarlos como _no aplica_, como es probable que en futuro procesos me aparezca nuevamente porque es alcanzable por los términos que uso para buscar. Será bueno que inmediatamente sea reconocido y descartado de los papers a clasificar.
2. si la clasificación la realicé leyendo el paper completo, con la lectura del _abstract_ o con la lectura del título solamente.
3. en los papers seleccionados, la plataforma nos permitirá clasificarlo definiendo cuales de las afirmaciones que definí respalda. Si aporta con una afirmación nueva, me permitirá de finirla y relacionarlo.
4. en el mismo proceso anterior podré clasificar el paper metodológicamente.

* Si mientras realizo esta tarea pasa mucho tiempo, puedo volver a procesar los repositorios y agregar los papers que antes no encontré, los cuales se agregan a la lista anterior. Cada vez que proceso los repositorios, el Estado del arte cambia su fecha de última actualización. Una vez doy por terminado el trabajo, al momento de relacionar el paper en construcción con el Estado del Arte, mi paper tomará la fecha de última actualización del Estado de Arte. Esto me permitirá seguir alimentándolo para usarlo como estructura de referencia en futuros papers, esto simplificará mi trabajo pues en cada ocasión sólo deberé procesar los papers nuevos.

## Trabajo Colaborativo

Tanto el repositorio de Datos como el de Estado del Arte, están pensados para posibilitar el trabajo colaborativo. En el caso del repositorio de Datos nos referimos al trabajo del conjunto de autores y sus colaboradores. Pero en el caso del repositorio de Estados del Arte esto cobra otra dimensión, se pueden formar comunidades donde cada investigador o grupo de investigación aporte al proceso de un Estado del Arte del cual todos pueden hacer uso.

Ambos repositorios pueden estar en una misma plataforma y contar con herramientas que faciliten la redacción y diagramación del paper, siendo éste el último resultado de este trabajo. Si contáramos con una plataforma de esta profundidad, los papers quedarían inmediatamente relacionados con un estado del arte y más profundamente caracterizado por las afirmaciones sobre las cual trabaja y aporta. Sin duda para un usuario externo que busca información sería mucho más simple llegar a la información que necesita y mantenerse actualizado. Bastaría con suscibirse a los Estados del Arte que desea seguir, incluso podría priorizar las afirmaciones que le interesa trabajar.