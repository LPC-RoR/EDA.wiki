**EDA** Es un proyecto para la construcción de un repositorio de **publicaciones científicas**. Pero a diferencia de otros repositorios, EDA contempla además una plataforma para gestionar **publicaciones en construcción**. Podríamos entonces decir que EDA administra el ciclo de vida completo de una publicación científica.

> EDA : Estado Del Arte, es el nombre que se le dio al proyecto porque la primera versión se hacía cargo sólo de esta parte del problema, quizá en algún minuto sea rebautizado.

En un primer levantamiento del problema, concluimos que el problema en general contaba con tres contextos funcionales con propósitos específicos:

1. Repositorio de Publicaciones (_en el sentido tradicional_)
1. Repositorio de Datos. Como un complemento necesario del primero.
1. Repositorio de Estados del Arte. Una necesidad antes no comprendida.

Este primer ejercicio de análisis (_antes fue nuestro home_) quedo registrado en nuestro documento [Modelamiento Preliminar](https://github.com/LPC-RoR/EDA/wiki/Modelamiento-Preliminar).

Finalmente decidimos integrar todo en un mismo proyecto que cubriera TODO el ciclo de vida de una publicación. La razón de esto es simple, al momento de analizar cada repositorio por separado nos dimos cuenta que cada uno de ellos depende funcionalmente de forma importante de los otros dos.

### Caracterización del problema

Hemos comenzado a documentar los problemas que nos parecen relevantes de abordar en el desarrollo para poder planificar adecuadamente su construcción. Tenemos un documento que cumple ese propósito llamado [Caracterización del problema](https://github.com/LPC-RoR/EDA/wiki/Caracterizaci%C3%B3n-del-Problema).

### Clasificación de publicaciones

Ya centrados en la tarea de construir un repositorio de **estados del arte** realizamos un primer ejercicio de clasificación de publicaciones con 5 publicaciones. Esto nos permitió modelar el contexto semántico en el cual se clasificarían y estimar el grado de dificultad que la tarea tendrá para nuestro desarrollo.

### Clasificación de Publicaciones

Con el fin de poder explorar alternativas al clásico buscador de índice invertido, modelamos remplazándolo por una estructura de datos que simula un contexto semántico. La viabilidad de esta solución se verá puesta a prueba y nos permitirá decidir por una u otra opción o quizá por una estructura mixta.

Una parte de este primer ejercicio esta en el documento [Clasificación de Publicaciones](https://github.com/LPC-RoR/EDA/wiki/Clasificaci%C3%B3n-de-Publicaciones).

> No incluimos en el documento la clasificación de los _abstract_ de las publicaciones por su complejidad, esperamos pronto agregar un documento con dicha información simplificada.

### Modelo Integrado

Todo este trabajo nos permitió la elaboración de un primer modelo integrado, que en un sólo repositorio gestiona lo que antes se planteo como tres repositorios independientes. Producto del trabajo que se realizó para integrar los tres repositorios los modelos cambiaron un poco de los presentados originalmente. Este modelo es presentado en el documento [Modelo Integrado V 1.0](https://github.com/LPC-RoR/EDA/wiki/Modelo-Integrado-V-1.0)

### Desarrollo de la aplicación

El modelo anterior se utilizó para comenzar el desarrollo de la aplicación según un proyecto que por ahora son sólo hitos generales. Y es que dado que se trata de un proyecto de características especiales, es necesario poner los pies sobre el suelo y evaluar que tecnologías tendremos disponibles para abordar el problema.