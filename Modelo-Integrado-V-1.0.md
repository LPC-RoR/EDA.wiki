![Modelo Integrado](https://github.com/LPC-RoR/EDA/blob/main/Modelo%20Integrado.jpeg)

<table>
<thead>
  <tr>
    <th>Modelo</th>
    <th>Tipo</th>
    <th>Inflexion</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Institucion</td>
    <td>Entidad</td>
    <td>SI</td>
  </tr>
  <tr>
    <td>Departamento</td>
    <td>Entidad</td>
    <td>NO</td>
  </tr>
  <tr>
    <td>Investigador</td>
    <td>Entidad</td>
    <td>SI</td>
  </tr>
  <tr>
    <td>Registro</td>
    <td>Entidad</td>
    <td>NO</td>
  </tr>
  <tr>
    <td>Publicacion</td>
    <td>Entidad</td>
    <td>SI</td>
  </tr>
  <tr>
    <td>Cita</td>
    <td>Entidad</td>
    <td>plural</td>
  </tr>
  <tr>
    <td>Autor</td>
    <td>Relacion</td>
    <td>SI</td>
  </tr>
  <tr>
    <td>Repositorio</td>
    <td>Entidad</td>
    <td>NO</td>
  </tr>
  <tr>
    <td>Origen</td>
    <td>Relacion</td>
    <td>SI</td>
  </tr>
  <tr>
    <td>Agregacion</td>
    <td>Relacion</td>
    <td>SI</td>
  </tr>
  <tr>
    <td>Concepto</td>
    <td>Entidad</td>
    <td>NO</td>
  </tr>
  <tr>
    <td>Referencia</td>
    <td>Relacion</td>
    <td>plural</td>
  </tr>
  <tr>
    <td>Metodología</td>
    <td>Entidad</td>
    <td>plural</td>
  </tr>
</tbody
</table>

```
rails g scaffold Elemento elemento:string:index
rails g scaffold Publicacion titulo doi revista_id annio:integer paginas idioma_id link abstract
rails g scaffold Revista nombre link
rails g scaffold Investigador nombre:string:index orcid link
rails g scaffold Autor publicacion_id investigador_id
rails g scaffold Idioma idioma
rails g scaffold Cita cita calificacion publicacion_id