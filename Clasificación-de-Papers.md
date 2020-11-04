Con el propósito de fundamentar la elección de la estructura de Clasificación de papers, realizamos un ejercicio con 5 publicaciones:

* A comparison of arthropod abundance and arthropod mediated predation services in urban green spaces
* A comparison of bee communities of Chicago green roofs, parks and prairies
* A Comparison of Social Bee–Plant Networks between Two Urban Areas
* A spatial framework for targeting urban planning for pollinators and people with local stakeholders: A route to healthy, blossoming communities?
* An assessment of bumblebee (Bombus spp) land use and floral preference in UK gardens and allotments cultivated for food

Veamos un primer ejemplo del Modelo semántico donde ubicamos los papers. Este modelo se construye sólo con información presente en los títulos.

Modelo:
![Modelo Títulos](https://github.com/LPC-RoR/EDA/blob/main/Modelo%20Titulos.jpeg)

### Relación de agregación

La primera observación obvia desde el modelo es la necesidad de establecer en él niveles de agregación por ejemplo: partiendo de un **arthropod** podemos acceder a **bee** y **bumblebee** que son dos tipos de ellos. O por ejemplo los niveles de agregación **urban areas** -> **urban green spaces** -> **gardens**. Nuestra aplicación debe poder construir estos niveles de agregación en la medida que se realiza el trabajo de clasificación.

### aspectos distinguibles}

Actúa como una relación débil, se trata de propiedades o aspectos que son distinguibles en una entidad y que son susceptibles de ser medidos, observados, comparados, etc. Evité premeditadamente la palabra propiedad, porque no se trata sólo de propiedades. Por ejemplo, **floral preference** es un aspecto distinguible de **bee** o de **arthropod**, más bien de una comunidad de ellos, pero no una propiedad de alguna de ellas en particular. Es difícil que **floral preference** sea tratado como una entidad en un paper específico, pero hay otros donde esto sí puede ocurrir. Por ejemplo con la entidad **healthy, blossoming communities** En este caso es tratado como un concepto, es decir una entidad, pero es probable que en otro, por ejemplo uno que se pregunte que debe satisfacer una comunidad para recibir esta denominación, pueda ser tratada como aspecto distinguible. Tratándose de una publicación científica la diferencia entre uno nace de un criterio práctico, aquellas entidades o conceptos que se medirán, evaluarán, compararán o describirán en base a datos deben ser tratados como aspectos distinguibles. Todo lo demás es una entidad.

### Paper

Una vez modelado el contexto semántico del paper, es posible ubicarlo como el punto donde confluyen un conjunto de entidades y aspectos distinguibles.

Si pensamos este ejercicio de modelamiento en un contexto colaborativo aparecen otras consideraciones:

* Es posible que para dos miembros del equipo haya diferencias en el criterio de clasificación, debe existir un método para mediar y resolver este tipo de contiendas.
* Si un miembro del equipo está escribiendo un paper debería porder modelar su título de la misma forma que se hace con los los papers de referencia. Pero su paper se debe poder diferenciar de los demás, de forma que a partir del modelo del título se pueda rápidamente acceder a los papers semánticamente próximos con facilidad.
