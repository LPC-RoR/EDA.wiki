### Expresiones regulares para el manejo de autores
> "HGS Z OTARELLI1 , DM E VANS2 , LR B EGO3 , SH S OFIA1"

> "ASHLEY B. BENNETT 1 , * and SARAH T. LOVELL 1"

> "Rebecca Tonietto a,b,∗ , Jeremie Fant b , John Ascher c , Katherine Ellis d , Daniel Larkin b" 

> "Chloe C. Bellamy a, , Alexander P.N. van der Jagt a , Shelley Barbour a , Mike Smith b , Darren Moseley a"

> "Gemma Foster 1 & James Bennett 2 & Tim Sparks 3"

![Automata Detalle Autores](https://github.com/LPC-RoR/EDA/blob/main/Automata%20Detalle%20Autores.jpeg)

```
	def procesa_autores(detalle_autores)
		st = 0
		resultado = []
		nombre = ''
		llave = []
		detalle_autores.strip.split('').each do |c|
			case st
			when 0 # INICIO
				if c.match(/[a-z1-9]/) # llave
					llave << c
					st = 1
				elsif c.match(/[A-Z]/) # Inicio Nombre
					nombre = c
					st = 3
				else # FATAL
					st = 100
				end
			when 1 # llave
				if c.match(/\s/) # fin llave
					st = 2
				elsif c.match(/,/) # separador de llave
					st = 0
				else # FATAL
					st = 100
				end
			when 2 # fin llave
				if c.match(/\s/) # se queda ahi mismo
				elsif c.match(/,/) # separador de llave
					st = 0
				elsif c.match(/[A-Z]/) # Inicio Nombre
					nombre = c
					st = 3
				else # FATAL
					st = 100
				end
			when 3 # Inicio Nombre
				if c.match(/[a-zA-Z]/) # se queda ahi mismo
					nombre += c
				elsif c.match(/\s/) # fin de nombre
					nombre += c
					st = 4
				else # FATAL
					st = 100
				end
			when 4 # fin de Nombre
				if c.match(/\s/) # se queda ahi mismo
				elsif c.match(/[A-Z]/) # inicio Inicial/Apellido?
					nombre += c
					st = 5
				else # FATAL
					st = 100
				end
			when 5
				if c.match(/\./) #/ se queda ahi mismo
					nombre += c
					st = 6
				elsif c.match(/\s/) # fin Inicial
					nombre += c
					st = 8
				elsif c.match(/[a-zA-Z]/) # Apellido
					nombre += c
					st = 10
				else # FATAL
				st = 100
				end
			when 6
				if c.match(/[A-Z]/) # Inicial
					nombre += c
					st = 7
				elsif c.match(/\s/) # fin Inicial
					st = 8
				else # FATAL
					st = 100
				end
			when 7
				if c.match(/\./) # Inicial
					nombre += c
					st = 6
				elsif c.match(/\s/) # fin Inicial
					st = 8
				else # FATAL
					st = 100
				end
			when 8
				if c.match(/\s/) # Inicio Apellido
					nombre += c
				elsif c.match(/[a-zA-Z]/) # Inicio Apellido
					nombre += c
					st = 9
				else # FATAL
					st = 100
				end
			when 9
				if c.match(/[a-zA-Z]/) # Inicio Apellido
					nombre += c
					st = 10
				else # FATAL
					st = 100
				end
			when 10
				if c.match(/[a-zA-Z]/) # Apellido
					nombre += c
				elsif c.match(/[1-9]/) # llave
					llave << c
					st = 11
				elsif c.match(/\s/) # fin del apellido? (puede tener más palabras)
					st = 15
				else # FATAL
					st = 100
				end
			when 11
				if c.match(/\s/) # fin llave?
					st = 12
				elsif c.match(/,/) # fin nombre?
					st = 13
				else # FATAL
					st = 100
				end
			when 12
				if c.match(/\s/) # ahi mismo
				elsif c.match(/,/) # fin nombre?
					st = 13
				elsif c.match(/a/) # a de 'and'
					st = 16
				else # FATAL
					st = 100
				end
			when 13
				if c.match(/[,\s]/) # ahi mismo
				elsif c.match(/[a-z1-9\*]/) or c.ord == 8727 # llave
					llave << c
					st = 11
				elsif c.match(/[A-Z]/) # Inicio Nombre
					resultado << [nombre, llave]
					nombre = c
					llave = []
					st = 3
				else # FATAL
					st = 100
				end
			when 15
				if c.match(/\s/) # se queda ahi
				elsif c.match(/[A-Z]/) # Sigue el apellido
					nombre += c
					st = 10
				elsif c.match(/[b-z1-9]/) # key
					llave << c
					st = 11
				elsif c.match(/a/) # a letra de 'and'???
					st = 16
				elsif c.match(/[,&]/) # Fin Nombre
					resultado << [nombre, llave]
					nombre = ''
					llave = []
					st = 19
				else # FATAL
					st = 100
				end
			when 16
				if c.match(/\s/) # fin llave
					llave << c
				elsif c.match(/,/) # Fin Nombre?
					llave << 'a'
					st = 13
				elsif c.match(/n/) # n de 'and'
					st = 17
				else # FATAL
					st = 100
				end
			when 17
				if c.match(/d/) # d de 'and'
					st = 18
				else # FATAL
					st = 100
				end
			when 18
				if c.match(/\s/) # fin de 'and'
					resultado << [nombre, llave]
					nombre = ''
					llave = []
					st = 19
				else # FATAL
					st = 100
				end
			when 19
				if c.match(/\s/) # se queda ahí
				elsif c.match(/[A-Z]/) # Inicio de Nombre
					nombre = c
					st = 3
				else # FATAL
					st = 100
				end
			end
		end
		resultado << [nombre, llave]
		resultado
	end
```