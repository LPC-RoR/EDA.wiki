**EDA** Es una plataforma orientada a la gestión de publicaciones científicas. El proyecto nace sólo como un repositorio pero las pruebas iniciales y la constatación de necesidades importante de gestión nos han obligado a profundizar en la plataforma.

> EDA : Estado Del Arte, es el nombre que se le dio al proyecto porque la primera versión se hacía cargo sólo de esta parte del problema.

### Historia del proyecto

1. Modelamiento Preliminar
1. Primer Modelo Integrado
1. Segundo Modelo Integrado (En curso)

### Modelo Preliminar
Nuestra primera aproximación al problema fue darnos cuenta de que en realidad se trataba de tres problemas. Tres contextos funcionales.

1. **Repositorio de Publicaciones** (_en el sentido tradicional_). Este punto solo cubre la necesidad de _disponibilizar_ las publicaciones científicas. La típica estructura _repositorio-buscador_.
1. **Repositorio de Datos**. Es un requerimiento escuchado de alguien que trabaja en la academia. Se trata de un repositorio especializado en contener los **datos** de una publicación en particular (_al parecer por separado_). Sería una exigencia pronta a establecerse como un estándar.
1. **Repositorio de Estados del Arte**. Este es con toda seguridad el problema más importante: al preguntar por el uso que se les da a los dos puntos anteriores llegamos la necesidad de elaborar "estados del arte". El equivalente a decir "cuanto se sabe hasta la fecha" de un tema en particular.

Este primer ejercicio de análisis quedó registrado en nuestro documento [Modelamiento Preliminar](https://github.com/LPC-RoR/EDA/wiki/Modelamiento-Preliminar).

Al finalizar esta etapa decidimos unir los tres requerimientos en un sólo modelo, este fue el primer paso hacia nuestra plataforma.

### Primer modelo integrado

Nuestro primer modelo integrado requería una visión de la funcionalidad que proveería. Nuestras definiciones preliminares fueron las siguientes:

> Repositorio de publicaciones

En este punto hay una anomalía que nos inquietaba mucho. El juicio de que un repositorio dotado de un buscador de índice invertido tradicional (_tipo google_) **garantiza** el acceso a volúmenes grandes de información no se condice con la realidad. En primer lugar _no existen garantías de que se está alcanzando TODO lo buscado_, no importa cuan grande sea el puñado de _keywords_ utilizadas para ello, ni la calidad de las mismas. Además, una comunidad científica con muy malas prácticas a la hora de _etiquetar sus publicaciones con keywords_ sólo empeora esta situación.

> Repositorio de Datos

Se trata de un problema interesante, desde nuestra primera aproximación lo abordamos como una plataforma que posibilitara su uso colaborativo durante la preparación de la publicación. Se trata de un modelo que cubre todo el ciclo de vida de los datos, desde el manejo de los conjuntos de muestras iniciales, la caracterización de los procedimientos de medida/evaluación y de los test estadísticos aplicados, y en el final del ciclo, el registro de los datos obtenidos, y el almacenamiento de gráficos y las conclusiones.

> Repositorio de Estados del Arte

Este ha sido sin duda el gran desafío del proyecto. En esta primera versión integrada decidimos implementarla sin buscador, más precisamente decidimos **visibilizar el buscador**. Modelamos una malla conceptual sobre la cual descansan las publicaciones. Nuestra idea era modelar la _cercanía semántica entre las publicaciones_ y valernos de ella para acceder de forma natural al conjunto de publicaciones necesarias para fundar nuestro estado del arte. Construimos la aplicación e hicimos pruebas. Pero nuestra intuición era cierta. Esta malla conceptual permite el acceso (_como el buscador que remplaza_) pero a la vez pone una nube difusa de conceptos difícil de manejar. La proximidad semántica es inalcanzable desde esta estructura y tampoco existen garantías sobre la totalidad del acceso, es decir reproducimos lo que antes nos proporcionaba el buscador, sólo que ahora contamos con datos que nos permiten ver cómo es que esto ocurre.

En nuestro primer desarrollo abordamos el ingreso de publicaciones por dos vías: ingreso manual usando como fuente directa un pdf de la publicación y la carga de una lista de publicaciones desde un archivo de formato `.bib`. Para el ingreso directo construimos un analizador que permite ingresar la lista completa de autores como está en la publicación y la depura antes de almacenarla. Ver en [Detalle de Autores](https://github.com/LPC-RoR/EDA/wiki/Detalle-Autores). De la carga de archivo .bib, documentamos la función para extraer los artículos desde el archivo en: [Carga archivos .bib](https://github.com/LPC-RoR/EDA/wiki/Carga-archivos-bib).

Para construir la aplicación en esta etapa modelamos la relación entre la publicación y la malla conceptual que la contextualiza: [Clasificación de Publicaciones](https://github.com/LPC-RoR/EDA/wiki/Clasificaci%C3%B3n-de-Publicaciones).

El modelo de datos utilizado en esta primera implementación y nuestro primer modelo del ciclo de vida de una publicación esta en: [Modelo Integrado V 1.0](https://github.com/LPC-RoR/EDA/wiki/Modelo-Integrado-V-1.0)

La conclusión más valiosa de nuestro primer modelo es haber podido mirar desde los datos, qué posibilidades tenemos y cuales no desde un mapa conceptual como el que proporcionan los índices de un buscador. Algo del detalle de este ejercicio y nuestra conclusión en: [Keywords y Buscadores de índice invertido](https://github.com/LPC-RoR/EDA/wiki/Keywords-y-Buscadores-de-Indice-Invertido)

### Caracterización del problema

Hemos comenzado a documentar los problemas que nos parecen relevantes de abordar en el desarrollo para poder planificar adecuadamente su construcción. Tenemos un documento que cumple ese propósito llamado [Caracterización del problema](https://github.com/LPC-RoR/EDA/wiki/Caracterizaci%C3%B3n-del-Problema).
