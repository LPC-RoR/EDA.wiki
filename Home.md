## EDA (Estado del Arte)

Si imaginamos el Modelo de Datos de una base de datos que contienen todas las publicaciones científicas sería como el siguiente:

![Modelo de Datos Paper](https://github.com/LPC-RoR/EDA/blob/main/paper.jpeg)

El él, las _Instituciones_ habilitadas para generar identificadores _DOI_, realizan una especie de _registro_ al asignarles el identificador. Esta relación más la relación de _autoría_, en la cual el _paper_ se relaciona con uno o más _investigadores_, los que se identifican de manera única con su identificador _ORCID_, determinan todas las relaciones que definen el _origen_ del _paper_.

Los repositorios actuales además de cubrir esta información y de permitir subir el paper obviamente, almacenan información de las consultas al _paper_ y las citas. Información relevante para dimensionar el impacto de la publicación.

Los aspectos que no están cubiertos son:

* Los datos generados por el trabajo. Responsabilidad que al parecer se le asigna a la institución.
* El _Estado del Arte_, en este esquema pareciera no tener importancia pero es un tema que tiene un impacto feroz en la productividad
* Trabajo colaborativo. 