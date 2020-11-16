**EDA** Es una plataforma orientada a la gestión de publicaciones científicas. El proyecto nace sólo como un repositorio pero las pruebas iniciales y la constatación de necesidades importante de gestión nos han obligado a profundizar en la plataforma.

> EDA : Estado Del Arte, es el nombre que se le dio al proyecto porque la primera versión se hacía cargo sólo de esta parte del problema.

### Historia del proyecto

1. Modelamiento Preliminar
1. Primer Modelo Integrado
1. Segundo Modelo Integrado (En curso)

### Modelo Preliminar
Nuestra primera aproximación al problema fue darnos cuenta de que en realidad se trataba de tres problemas. Tres contextos funcionales.

1. Repositorio de Publicaciones (_en el sentido tradicional_). Este punto solo cubre la necesidad de _disponibilizar_ las publicaciones científicas. La típica estructura _repositorio-buscador_.
1. Repositorio de Datos. Se trata de un requerimiento escuchado de alguien que trabaja en la academia. Se trata de un repositorio especializado en contener los **datos** de una publicación en particular (_al parecer por separado_). Sería una exigencia pronta a establecerse como un estándar.
1. Repositorio de Estados del Arte. Este es con toda seguridad el problema más importante: al preguntar por el uso que se les da a los dos puntos anteriores llegamos la necesidad de elaborar "estados del arte". El equivalente a decir "cuanto se sabe hasta la fecha" de un tema en particular.

Este primer ejercicio de análisis (_antes fue nuestro home_) quedó registrado en nuestro documento [Modelamiento Preliminar](https://github.com/LPC-RoR/EDA/wiki/Modelamiento-Preliminar).

Al finalizar esta etapa decidimos unir los tres requerimientos en un sólo modelo, este fue el primer paso hacia nuestra plataforma.

### Caracterización del problema

Hemos comenzado a documentar los problemas que nos parecen relevantes de abordar en el desarrollo para poder planificar adecuadamente su construcción. Tenemos un documento que cumple ese propósito llamado [Caracterización del problema](https://github.com/LPC-RoR/EDA/wiki/Caracterizaci%C3%B3n-del-Problema).

### Primer modelo integrado

### Clasificación de publicaciones

Ya centrados en la tarea de construir un repositorio de **estados del arte** realizamos un primer ejercicio de clasificación de publicaciones con 5 publicaciones. Esto nos permitió modelar el contexto semántico en el cual se clasificarían y estimar el grado de dificultad que la tarea tendrá para nuestro desarrollo.

Con el fin de poder explorar alternativas al clásico buscador de índice invertido, modelamos remplazándolo por una estructura de datos que simula un contexto semántico. La viabilidad de esta solución se verá puesta a prueba y nos permitirá decidir por una u otra opción o quizá por una estructura mixta.

Una parte de este primer ejercicio esta en el documento [Clasificación de Publicaciones](https://github.com/LPC-RoR/EDA/wiki/Clasificaci%C3%B3n-de-Publicaciones).

> No incluimos en el documento la clasificación de los _abstract_ de las publicaciones por su complejidad, esperamos pronto agregar un documento con dicha información simplificada.

### Modelo Integrado

Todo este trabajo nos permitió la elaboración de un primer modelo integrado, que en un sólo repositorio gestiona lo que antes se planteo como tres repositorios independientes. Producto del trabajo que se realizó para integrar los tres repositorios los modelos cambiaron un poco de los presentados originalmente. Este modelo es presentado en el documento [Modelo Integrado V 1.0](https://github.com/LPC-RoR/EDA/wiki/Modelo-Integrado-V-1.0)

### Desarrollo de la aplicación

El modelo anterior se utilizó para comenzar el desarrollo de la aplicación según un proyecto que por ahora son sólo hitos generales. Y es que dado que se trata de un proyecto de características especiales, es necesario poner los pies sobre el suelo y evaluar que tecnologías tendremos disponibles para abordar el problema.