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
    <td>Idioma</td>
    <td>Entidad</td>
    <td>NO</td>
  </tr>
  <tr>
    <td>Revista</td>
    <td>Entidad</td>
    <td>plural</td>
  </tr>
  <tr>
    <td>Publicacion</td>
    <td>Entidad</td>
    <td>SI</td>
  </tr>
  <tr>
    <td>Texto</td>
    <td>Entidad</td>
    <td>NO</td>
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