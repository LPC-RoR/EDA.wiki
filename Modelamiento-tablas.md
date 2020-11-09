Las Bases de Datos relacionales, se modelan en modelos ER (entidad-relación), usamos una simplificación de este modelo, que básicamente muestra las _tablas_ usadas para representar las _entidades_ y las _tablas_ necesarias para implementar una relación _muchos a muchos_

Un ejemplo de **entidad** es por ejemplo: una **publicación** (científica). Las **entidades** tienen **atributos**. En términos prácticos la **entidad** es la que le da nombre a la tabla y los **atributos** son los campos de la tabla.

Los atributos de la entidad **publicación** son por ejemplo **fecha de publicación**, **titulo**, etc. Alguno habrá pensado que un atributo obvio es **autor**, pero en este caso debe ser tratada como otra entidad, ya que una **publicación** puede tener muchos **autores** y en sentido contrario un **autor** puede participar en muchas **publicaciones**.

Lo anterior me lleva al siguiente problema: cómo _relacionar_ información de la tabla de **autores** con la información de la tabla de **publicaciones** de tal forma que al seleccionar un **autor** en particular, se pueda acceder a todas sus **publicaciones** y en sentido contrario, al estar parado en una **publicacion** en particular, poder acceder a la información de todos sus autores. La única forma de resolver esto es usando una tabla adicional para almacenar la información de la _relación_

La **relación** descrita en el problema anterior se llama **muchos a muchos**.

![Modelo Paper Autor Investigador](https://github.com/LPC-RoR/EDA/blob/main/ER-Paper-autor-investigador.jpeg)

En la figura anterior se modela esta _relación_. En el caso de las relaciones _muchos a muchos_ se requiere de una tabla adicional llamada _tabla join_ que se ocupa para registrar _que investigadores son los que escribieron una determinada publicación_ o, en sentido contrario, _que publicaciones han sido escritas por un determinado investigador_. En este caso la _tabla join_ es la tabla **Autor**

Hay relaciones mas simples que esa: **relación uno a uno**, **relación uno a muchos**

Un ejemplo de relación **uno a uno** es la relación entre la tabla de **empleados** de una empresa y la tablas de **usuarios** de su sistema de gestión, _cada empleado tiene solo una cuenta de usuario en el sistema_ y viceversa. Un ejemplo de relación **uno a muchos** es la relación entre la tabla **empresa** y la tabla **sucursales**

![Relaciones](https://github.com/LPC-RoR/EDA/blob/main/relaciones.jpeg)

Y esta es la forma en que se modelan esta relaciones.