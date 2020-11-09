**EDA** Es un proyecto para la construcción de un repositorio de **publicaciones científicas**. Pero a diferencia de otros repositorios, EDA contempla además una plataforma para gestionar **publicaciones en construcción**. Podríamos entonces decir que EDA administra el ciclo de vida completo de una publicación científica.

> EDA : Estado Del Arte, es el nombre que se le dio al proyecto porque la primera versión se hacía cargo sólo de esta parte del problema, quizá en algún minuto sea rebautizado.

En un primer levantamiento del problema, concluimos que el problema en general contaba con tres contextos funcionales con propósitos específicos:

1. Repositorio de Publicaciones (_en el sentido tradicional_)
1. Repositorio de Datos. Como un complemento necesario del primero.
1. Repositorio de Estados del Arte. Una necesidad antes no comprendida.

Este primer ejercicio de análisis (_antes fue nuestro home_) quedo registrado en nuestro documento [Modelamiento Preliminar](https://github.com/LPC-RoR/EDA/wiki/Modelamiento-Preliminar).

Finalmente decidimos integrar todo en un mismo proyecto que cubriera TODO el ciclo de vida de una publicación. La razón de esto es simple, al momento de analizar cada repositorio por separado nos dimos cuenta que cada uno de ellos depende funcionalmente de forma importante de los otros dos.


