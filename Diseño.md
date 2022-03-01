El proyecto se ha llevado a cabo haciendo uso de Laravel 9 en el backend y Angular 13 para el frontend.

## En el backend
* Para la autenticación mediante token se ha empleado el paquete "laravel/sanctum" por tener soporte oficial del propio framework y adaptarse 
  al tipo de proyecto que se ha realizado. Permite una instalación y un uso casi transparente dentro del propio framework, que para los 
  requisitos que la prueba solicitaba, generaba muy buenos resultados. Además, el propio paquete permite gestión de permisos por token, 
  revocar uno o todos los token de un usuario determinado, etc. Esto es un punto a favor dado que facilitaría la escalabilidad del proyecto en 
  caso de que fuese real y los requisitos del proyecto se viesen cambiados en el futuro.

* Para la gestión de cron jobs dentro de Laravel se han utilizado las herramientas de consola "app/Console" que el propio framework pone a 
  disposición. Para mejorar la legibilidad del archivo "Kernel.php" que es donde se programan las tareas del cron, se ha realizado un Closure. 
  En el "Schedule" se han programado dos tiempos excluyentes; una para cuando el sistema está en producción, donde la tarea se ejecutaría cada 
  día a las 05:00, y otra para cuando el sistema está en desarrollo que se ejecutaría cada minuto y facilita el análisis de esta 
  funcionalidad.
* Se han definido las rutas pertinentes.
* Para asegurar la ruta de crear artículo, que es la única ruta protegida de nuestra API, se ha utilizado el middleware "'auth:sanctum'" que 
  viene definido por el propio paquete y verifica que el token enviado por el usuario sea válido.
* Se han creado las tablas de la base de datos mediante "migrations" y se han incluido "seeders" tanto para "Usuarios" como para "Artículos". 
  Facilitando así, incluir datos de prueba en el sistema.
* La API envía el listado de artículos paginado para disminuir los datos enviados al cliente así como el tiempo de espera para procesar cada 
  solicitud.
* Se han creado "Requests" específicas para determinadas solicitudes que así lo han requerido, como el endpoint de "Crear Artículo" a fin de 
  validar los datos que recibe el sistema como entrada antes de procesarlos en la base de datos. Esta forma de validar los datos es más 
  transparente y deja el controlador más limpio.

Para probar el backend se ha utilizado como herramienta "Postman", pues permite tanto probar cada uno de los endpoints como generar una documentación de cada endpoint de la API. Esta documentación puede consultarse en el siguiente enlace:
[https://documenter.getpostman.com/view/16505736/UVksKZBb](https://documenter.getpostman.com/view/16505736/UVksKZBb)

## En el frontend: 
* Se ha estructurado la aplicación en las siguientes subcarpetas a fin de mejorar la organización del proyecto:
  * **Core**: Integra las funcionalidades principales y comunes de la aplicación. Aquí se encuentra todo el código que es general y común a 
    toda la aplicación. Nos encontramos "services" como el de Token, que se encarga de obtener el token al autenticarse, comprobar si un 
    usuario está autenticado..., "interceptors" que capturan las salidas http de nuestra aplicación mediante httpClient y nos permiten 
    manipularlas. En nuestro caso, hemos empleado un interceptor para inyectar en los headers el token del usuario, evitando tener que 
    añadirlo a cada petición que se hiciera en el sistema.
  * **Features**: Integra las características de nuestra aplicación de forma modular. Es un conjunto de componentes y servicios que 
    principalmente cumplen un objetivo común. Por ejemplo: Las features de "Articles" incluyen un servicio que nos permite obtener y crear 
    artículos, y componentes que permiten representar la información en la aplicación.
  * **Pages**: Son las páginas completas de nuestra aplicación. No suelen incluir ningún tipo de condicional ni lógica de programación. 
    Simplemente se encargan de agrupar las features del sistema que se quieren mostrar en esa página.
  * **Shared**: Incluye componentes que se comparten a lo largo de todo el sistema. Estos componentes son principalmente de carácter visual y 
    no tienen significado por sí solos en nuestra aplicación. Por ejemplo: botones, mensajes de alerta...
* Se han realizado validaciones de los formularios "Crear artículo" y "Login". En el primero de ellos se ha validado en tiempo real usando 
  los "Validator" de Angular y en la vista de "Login" se ha renderizado el mensaje de error del propio servidor. El motivo de incluirlas por 
  separado es el de mostrar las diferencias entre uno y otro, aunque lo ideal sería incluir ambos tipos de validaciones en todas las 
  peticiones.
* Para controlar que el usuario esté autenticado para la ruta de crear artículo se ha hecho uso de un Guard, que podemos encontrar en 
  "Core/guards/is-logged-in.guard.ts". El funcionamiento de los Guard es similar a los Middleware en Laravel, aunque en este caso se encarga 
  de verificar si se puede activar un componente, un hijo de un componente...
* Para mejorar la experiencia de usuario en la aplicación se ha incluido un spinner que se muestra mediante un interceptor cada vez que se 
  realiza una solicitud "http" evitando que el usuario pueda ver cómo se renderiza el documento.
* El diseño CSS de la aplicación se ha realizado utilizando únicamente CSS en lugar de utilizar un framework como bootstrap. Se ha utilizado 
  Scss para evitar generar código repetido.