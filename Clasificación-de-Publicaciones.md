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

Esta es una diferencia significativa respecto al manejo de información de información de un _buscador de índice invertido_. En un buscador clásico los términos indexados no guardan relación entre sí. Pero ¿por qué esto aporta valor a la estructura?

Se trata de construir con estas relaciones de agregación, grupos de conceptos que pueden ser vistos como _grupos de proximidad semántica_. Estos grupos nos dan acceso a publicaciones cercanas semánticamente sin que para ello medie un proceso de indexación/búsqueda.

### aspectos distinguibles

Actúa como una relación débil, se trata de propiedades o aspectos que son distinguibles en una entidad y que son susceptibles de ser medidos, observados, comparados, etc. Evité premeditadamente la palabra propiedad, porque no se trata sólo de propiedades. Por ejemplo, **floral preference** es un aspecto distinguible de **bee** o de **arthropod**, más bien de una comunidad de ellos, pero no una propiedad de alguna de ellas en particular. Es difícil que **floral preference** sea tratado como una entidad en una publicación específica, pero hay otros donde esto sí puede ocurrir. Por ejemplo con la entidad **healthy, blossoming communities** En este caso es tratado como un concepto, es decir una entidad, pero es probable que en otro, por ejemplo uno que se pregunte que debe satisfacer una comunidad para recibir esta denominación, pueda ser tratada como aspecto distinguible. Tratándose de una publicación científica la diferencia entre uno nace de un criterio práctico, aquellas entidades o conceptos que se medirán, evaluarán, compararán o describirán en base a datos deben ser tratados como aspectos distinguibles. Todo lo demás es una entidad.

> Una segunda revisión del problema me aclara respecto a la diferenciación de _entidad_ y _aspecto distinguible_. En realidad son la misma cosa: toda entidad fue alguna vez sólo un aspecto distinguible, una distinción en alguna publicación científica. Por otro lado, es probable que una entidad pueda ser reformulada o profundizada, en el segundo caso se distinguirán en ella casos que permitirán clasificarla con más detalle sumando algún nivel de agregación, pero también es posible que no sobreviva al ser reformulada, no importa cuanto tiempo se le haya considerado una entidad perfectamente distinguible. Las propiedades de ambas distinciones deben estar unidas en un mismo objeto que llamaremos **concepto**

### Publicación

Una vez modelado el contexto semántico de la publicación, es posible ubicarlo como el punto donde confluyen un conjunto de entidades y aspectos distinguibles.

Si pensamos este ejercicio de modelamiento en un contexto colaborativo aparecen otras consideraciones:

* Es posible que para dos miembros del equipo haya diferencias en el criterio de clasificación, debe existir un método para mediar y resolver este tipo de contiendas.
* Si un miembro del equipo está escribiendo una publicación debería poder modelar su título de la misma forma que se hace con los las publicaciones de referencia. Pero su publicación se debe poder diferenciar de los demás, de forma que a partir del modelo del título se pueda rápidamente acceder a las publicaciones semánticamente próximas con facilidad.
