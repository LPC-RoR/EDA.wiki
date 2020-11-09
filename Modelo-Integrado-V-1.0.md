_(para una explicación simple de la forma en que modelamos, visite [Modelamiento de Tablas](https://github.com/LPC-RoR/EDA/wiki/Modelamiento-tablas) )_

Esta primera versión del _modelo integrado_ pone el foco en los datos necesarios para la _carga y clasificación de publicaciones_. NO considera:

* Un modelo de `usuario`. La pregunta principal en este punto es definir qué información será privada de un usuario y cual pública. En la tabla de abajo en la columna `usuario` se encuentra una primera aproximación. Básicamente se establece una diferencia obvia entre una publicación _en preparación_ de una publicación _ya publicada_. En esta revisión entra en juego el concepto de _equipo de trabajo_: entendiendo que si el trabajo es realizado por un equipo de personas, más información se puede compartir sin riesgo de deterioro de los datos.

* Un modelo colaborativo. Básicamente diseñar un ambiente de usuarios distribuido y herramientas para el trabajo colaborativo.

![Modelo Integrado](https://github.com/LPC-RoR/EDA/blob/main/Modelo%20Integrado.jpeg)

Para el análisis funcional de la plataforma usaremos como primera referencia el ciclo de vida la publicación:

![Ciclo](https://github.com/LPC-RoR/EDA/blob/main/Ciclo.jpeg)

En él podemos ver que la primera etapa del ciclo es la construcción del **Estado del Arte**, proceso que no necesariamente concluye al momento de comenzar a **fundamentar la publicación en la que trabajamos**, incluso se puede seguir trabajando en él mientras se **procesan las datos** de la publicación. Una vez hayan concluido estos tres procesos, antes de comenzar con la redacción de la publicación, se da por cerrado y se establece la **fecha EDA** la cual nos permitirá reconstruir en el tiempo, cuáles publicaciones contenía nuestro _estado del arte_ al momento de redactar la publicación.

Nuestros plan de desarrollo es entonces: 
1. Construir una aplicación para construir Estados del Arte
1. Haremos que nos permita formalizar la publicación en la cual estamos trabajando y fundamentarla a partir de nuestro Estado del Arte 
1. Registrar todo el proceso en torno a los datos
1. Cerrar la preparación (establecer la fecha EDA)
1. Cargar una copia de la publicación
1. Cargar los detalles de la publicación (en la revista) y marcarla como **publicada**

<table>
<thead>
  <tr>
    <th>Modelo</th>
    <th>Tipo</th>
    <th>Inflexion</th>
    <th>Usuario</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Institucion</td>
    <td>Entidad</td>
    <td>SI</td>
    <td>público</td>
  </tr>
  <tr>
    <td>Departamento</td>
    <td>Entidad</td>
    <td>NO</td>
    <td>público</td>
  </tr>
  <tr>
    <td>Investigador</td>
    <td>Entidad</td>
    <td>SI</td>
    <td>público</td>
  </tr>
  <tr>
    <td>Registro</td>
    <td>Entidad</td>
    <td>NO</td>
    <td>público/privado (publicación en preparación)</td>
  </tr>
  <tr>
    <td>Idioma</td>
    <td>Entidad</td>
    <td>NO</td>
    <td>público</td>
  </tr>
  <tr>
    <td>Revista</td>
    <td>Entidad</td>
    <td>plural</td>
    <td>público</td>
  </tr>
  <tr>
    <td>Publicacion</td>
    <td>Entidad</td>
    <td>SI</td>
    <td>público/privado (publicación en preparación)</td>
  </tr>
  <tr>
    <td>Texto</td>
    <td>Entidad</td>
    <td>NO</td>
    <td>privado{investigador, equipos}</td>
  </tr>
  <tr>
    <td>Autor</td>
    <td>Relacion</td>
    <td>SI</td>
    <td>público</td>
  </tr>
  <tr>
    <td>Repositorio</td>
    <td>Entidad</td>
    <td>NO</td>
    <td>privado{investigador, equipos}</td>
  </tr>
  <tr>
    <td>Origen</td>
    <td>Relacion</td>
    <td>SI</td>
    <td>privado{investigador, equipos}</td>
  </tr>
  <tr>
    <td>Agregacion</td>
    <td>Relacion</td>
    <td>SI</td>
    <td>público</td>
  </tr>
  <tr>
    <td>Concepto</td>
    <td>Entidad</td>
    <td>NO</td>
    <td>público</td>
  </tr>
  <tr>
    <td>Referencia</td>
    <td>Relacion</td>
    <td>plural</td>
    <td>público</td>
  </tr>
  <tr>
    <td>Metodología</td>
    <td>Entidad</td>
    <td>plural</td>
    <td>privado{investigador, equipos}</td>
  </tr>
</tbody
</table>

```
$ rails g scaffold Institucion institucion
$ rails g scaffold Departamento departamento institucion_id:integer:index
$ rails g scaffold Investigador investigador:string:index orcid email departamento_id:integer:index
$ rails g scaffold Registro doi:index institucion_id:integer:index
$ rails g scaffold Idioma idioma
$ rails g scaffold Revista revista idioma_id:integer:index
$ rails g scaffold Publicacion titulo annio:integer paginas link abstract registro_id:integer:index revista_id:integer:index
$ rails g scaffold Texto texto calificacion publicacion_id
$ rails g scaffold Autor publicacion_id:integer:index investigador_id:integer:index
$ rails g scaffold Repositorio repositorio
$ rails g scaffold Origen repositorio_id:integer:index publicacion_id:integer:index
$ rails g scaffold Concepto concepto:string:index
$ rails g scaffold Agregacion categoria_id:integer:index concepto_id:integer:index
$ rails g scaffold Referencia concepto_id:integer:index publicacion_id:integer:index
$ rails g scaffold Metodologia metodologia publicacion_id:integer:index
$ rails g scaffold Recurso --skip-migration
```