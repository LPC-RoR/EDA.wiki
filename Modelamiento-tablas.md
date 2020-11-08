Las Bases de Datos relacionales, se modelan en modelos ER (entidad-relación), por simplicidad usamos una simplificación de este modelo, que básicamente muestra las _tablas_ usadas para representar las _entidades_ y las _tablas_ necesarias para implementar una relación _muchos a muchos_

Un ejemplo de **entidad** es por ejemplo: una _publicación_ (científica). Las **entidades** tienen **atributos**. En términos prácticos la **entidad** es la que le da nombre a la tabla y los **atributos** son los campos de la tabla.

Los atributos de la entidad **publicación** son por ejemplo **fecha de publicación**, **titulo**, etc. Alguno habrá pensado que un atributo obvio es **autor**, pero hay dos razones para pensar esto con más detenimiento.

1. es probable que quiera almacenar información de los autores más detallada y es ineficiente almacenar información del **autor** en cada **publicación**, esto último me hace pensar que sería bueno tener una tabla aparte con la información del autor.

1. una **publicación** puede tener más de un autor y muy probablemente un **autor** tendrá más de una **publicación**, y resulta que también es ineficiente almacenar información de todos las **publicaciones** en el registro de un **autor** (este es un ejemplo de relación muchos-a-muchos).

Lo anterior me lleva al siguiente problema: cómo **relacionar** información de una tabla de **autores** con la información de una tabla de **publicaciones** de tal forma que al seleccionar un **autor** en particular, se pueda acceder a todas sus **publicaciones** y en sentido contrario, al estar parado en una **publicacion** en particular, poder acceder a la información de todos sus autores.

La **relación** descrita en el problema anterior se llama **muchos a muchos**, como una forma de resumir que _una publicación puede estar relacionada con **muchos** autores y un autor puede estar relacionado con **muchas** publicaciones_.

![Modelo Paper Autor Investigador](https://github.com/LPC-RoR/EDA/blob/main/ER-Paper-autor-investigador.jpeg)

En la figura anterior se modela esta relación. En el caso de las relaciones _muchos a muchos_ se requiere de una tabla adicional llamada _tabla join_ que se ocupa para registra _que investigadores son los que escribieron un determinado paper_ o, en sentido contrario, _que papers han sido escritos por un determinado investigador_. En este caso esta _tabla join_ es la tabla **Autor**

Hay relaciones mas simples que esa: **relación uno a uno**, **relación uno a muchos**

Un ejemplo de relación **uno a uno** es frecuentemente la relación entre la tabla de **empleados** de una empresa y la tablas de **usuarios** de su sistema de gestión, _cada empleado tiene solo una cuenta de usuario en el sistema_. Un ejemplo de relación **uno a muchos** es por ejemple la relación entre la tabla **empresa** y la tabla **sucursales**

![Relaciones](https://github.com/LPC-RoR/EDA/blob/main/relaciones.jpeg)

Y esta es la forma en que se modelan esta relaciones.