# Requisitos
* PHP 8 y composer instalados
* Node y npm instalados
* Angular cli instalado (npm install -g @angular/cli)

# Instalando dependencias y ejecutando las aplicaciones

* Laravel:
> cd laravel

> composer install

> php artisan migrate:rollback (solo si se quieren borrar los datos existentes de la base de datos)

> php artisan migrate (solo si se quieren borrar los datos existentes de la base de datos)

> php artisan db:seed (solo si se quieren insertar datos ficticios en la tabla usuarios y articulos)

> php artisan serve (levanta servidor de prueba en http://localhost:8000 (si por algun caso el puerto estuviese ocupado se ocuparía el 
  siguiente, 8001)


* Angular: 

> cd angular

> npm install

> ng run dev

Si por algun motivo el puerto del servidor php ha cambiado (ya esté en uso por otra aplicación) tendríamos que actualizarlo en angular en la carpeta src/environments/environment.apiHost.

Para emular la ejecución de la tarea del cron, que en un entorno real se realizaría añadiendo la ejecución de un comadno al cron del sistema, podemos usar el siguiente comando:
> php artisan schedule:work

En su lugar si queremos añadirlo al cron de nuestro sistema, el comando que se añadiría sería:
> php artisan schedule:run

**NOTA**: A fin de desplegar la aplicación fácilmente se ha dejado incluido en este repositorio de github el fichero .env con el usuario y contraseña de la base de datos. Esto no es una buena práctica y en un entorno real nunca debería de hacerse. En esta ocasión se ha realizado a fin de facilitar la puesta en marcha de la aplicación para su prueba.