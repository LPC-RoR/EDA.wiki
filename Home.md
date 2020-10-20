## EDA (Estado del Arte)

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


