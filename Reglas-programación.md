# General
* Utilizar Setters y getters
* Los aspectos del administrador de la aplicación no deben ser accesibles por los clientes normales, esto evita muchos problemas.
* Todas las tablas añadidas a la base de datos MySQL deben hacerse a través de migraciones, esto permite a los compañeros desarrolladores reproducir la aplicación y la base de datos en el mismo orden y forma en que fueron hechas originalmente por los desarrolladores.

# Models
* Siempre heredan de "Model".
* Definición de Setters y getters.
* Escribir siempre un método para validar los datos.
* Validaciones en el modelo.
* Nombre del modelo siempre en singular.

# Controllers
* Nunca hacer eco en un controlador.
* No dejar dd() en controladores o vistas para la producción de páginas.

# Views
* Se trata de que todas las vistas que sean renderizadas por la aplicación sean del tipo de archivo, blade.php.
* No hacer mezcla de PHP con HTML.
* Todas las vistas deben extender un layout master desde /views/layout/app.blade.php; esto evita repetir el mismo código para la barra de navegación, etc. en todos los archivos de la aplicación.
* Utilice todos los métodos disponibles en la vista.
* Todo el texto simple en la aplicación debe ser renderizado usando un archivo lang, esto permitirá que la aplicación sea publicada en múltiples idiomas.
* Dentro de esos archivos los desarrolladores no deben abrir php dentro de la vista para preservar la seguridad de la aplicación.

# Routes
* Todas las rutas definidas en la aplicación estarán asociadas a un controlador, lo que significa que para renderizar una vista, la aplicación debe pasar por una ruta que luego pasa por el controlador.
* Sigue siempre el mismo formato de las primeras rutas. Mantener la uniformidad.

# Migraciones
* Crear archivos de migraciones con fecha actual.
* Utilizar snake case para los atributos relacionados con la base de datos.
* Nombres de tablas en bases de datos siempre en plural y modelos siempre en singular.

