![Modelo Integrado](https://github.com/LPC-RoR/EDA/blob/main/Modelo%20Integrado.jpeg)

```
rails g scaffold Elemento elemento:string:index
rails g scaffold Publicacion titulo doi revista_id annio:integer paginas idioma_id link abstract
rails g scaffold Revista nombre link
rails g scaffold Investigador nombre:string:index orcid link
rails g scaffold Autor publicacion_id investigador_id
rails g scaffold Idioma idioma
rails g scaffold Cita cita calificacion publicacion_id