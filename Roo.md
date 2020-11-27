### Setup

Comenzaremos agregando la gema roo a nuestro proyecto. Si usa Bundler 1.15 o superior, puede usar el comando `bundle add`.
```
$ bundle add roo
```

Esto agregará `roo` al `Gemfile` y lo instalará. Alternativamente, puede actualizar `Gemfile` e instalarlo manualmente.

Agregue esta línea a su `Gemfile`.
```
gem 'roo', '~> 2.8'
```

E instale
```
bundle install
```

### Creando una tarea Rake

Ahora que agregamos `roo`, podemos comenzar a trabajar en la característica actual.

Genera la tarea Rake
```
rails g task import data
```

Esto generará el archivo `import.rake` en `lib/tasks` donde "import" es el namespace y "data" es el nombre de la tarea.

Ahora que nuestra tarea está creada, actualice la descripción. También agregue un comando `puts` simple para asegurarnos de que se ejecute.
```
namespace :import do
  desc "Import data from spreadsheet" # update this line
  task data: :environment do
    puts 'Importing Data' # add this line
  end
end
```

Ejecute este comando en su consola
```
bundle exec rails import:data
```

Debería ver el texto "Importing Data" impreso en la consola.

### Importando los datos

Para simplificar, tengo un esquema `user` muy básico. Donde un usuario tiene dos campos, nombre y correo electrónico. Agregué el archivo de hoja de cálculo en `lib/data.xlsx` que contiene varias filas, cada una de las cuales representa un nuevo usuario que se creará.

Como puede ver, la primera fila de la hoja de cálculo representa los encabezados. Todo lo demás son los datos reales que necesitamos. Comencemos a implementar roo para que podamos mapear estos datos y crear los usuarios.

Primero, necesitaremos roo y abriremos la hoja de cálculo dentro de la tarea.
```
require 'roo'namespace :import do
  desc "Import data from spreadsheet"
  task data: :environment do
    puts 'Importing Data' # add this line    data = Roo::Spreadsheet.open('lib/data.xlsx') # open spreadsheet
  end
end
```

A continuación, tomemos la primera fila de la hoja de cálculo, ya que sabemos que esta es la fila del encabezado. Usaremos esto más adelante para crear un hash al mapear las filas con los datos que necesitamos.
```
data = Roo::Spreadsheet.open('lib/data.xlsx') # open spreadsheet
headers = data.row(1) # get header row
```

Ahora podemos mapear las filas de la hoja de cálculo y extraer los datos del usuario. Así es como se ve el código.
```
data = Roo::Spreadsheet.open('lib/data.xlsx') # open spreadsheet
headers = data.row(1) # get header row

data.each_with_index do |row, idx|
  next if idx == 0 # skip header

  # create hash from headers and cells
  user_data = Hash[[headers, row].transpose]

  if User.exists?(email: user_data['email'])
    puts "User with email '#{user_data['email']}' already exists"
    next
  end
  
  user = User.new(user_data)

  puts "Saving User with email #{user.email}"
  user.save!
end
```

Repasemos esto.

Hacemos un mapeo de cada fila en la hoja de cálculo usando `data.each_with_index`.

Si estamos en la primera fila (`idx == 0`), queremos continuar con la siguiente iteración porque esta es la fila del encabezado.

A continuación, creamos un nuevo hash que contiene los datos de la fila actual. Construimos este hash usando el array `headers` que tomamos anteriormente y la fila actual en la que estamos en el ciclo. Entonces, ¿qué está haciendo esta línea?

Comencemos con `Array#transpose`. No voy a sumergirme en el método `transpose`, pero esencialmente convierte columnas en filas cuando tienes una matriz multidimensional. Aquí hay una imagen rápida.

Así es como se ve la matriz antes de llamar a `transpose`.
```
[
  ['name', 'email'],
  ['john', 'john@test.com']
]
```

Y esto es lo que se devuelve al llamar a `transpose`.
```
[
  ['name', 'john'],
  ['email', 'john@test.com']
]
```

Al pasar el array anterior a `Hash []`, obtenemos un nuevo hash donde la `key` es el primer elemento de cada array anidado y su valor es el segundo. En nuestro caso, el hash coincide con los campos de usuario que necesitamos para crear una nueva entrada de base de datos.

```
user_data = Hash[[["name", "John"], ["email", "john@test.com"]]]
p user_data # {"name"=>"John", "email"=>"john@test.com"}
```

Luego, verificamos si ya existe un usuario con la dirección de correo electrónico actual. Si es así, imprimimos algo de texto en la consola y pasamos a la siguiente iteración sin guardar.
```
# next if user exists
if User.exists?(email: user_data['email'])
  puts "User with email #{user_data['email']} already exists"
  next
end
```

Y finalmente, si el usuario aún no existe, podemos crear una nueva instancia de usuario con los campos generados a partir de la fila actual y guardar el nuevo usuario en la base de datos.
```
user = User.new(user_data)

puts "Saving User with email '#{user.email}'"
user.save!
```

El código completo debería verse así.
```
8require 'roo'namespace :import do
  desc "Import data from spreadsheet"
  task data: :environment do
    puts 'Importing Data'    data = Roo::Spreadsheet.open('lib/data.xlsx') # open spreadsheet
    headers = data.row(1) # get header row    data.each_with_index do |row, idx|
      next if idx == 0 # skip header row      # create hash from headers and cells
      user_data = Hash[[headers, row].transpose]      # next if user exists
      if User.exists?(email: user_data['email'])
        puts "User with email #{user_data['email']} already exists"
        next
      end
      
      user = User.new(user_data)      puts "Saving User with email '#{user.email}'"
      user.save!
    end
  end
end
```


