# **Guia Akaunting Para Crear Un Custom Api**

Akaunting es un sistema de contabilidad de software libre creado en laravel en estos momentos esta utilizando la version 8.
Para mas informacion puedes visitar el [Repositorio De Akaunting](https://github.com/akaunting).

Este software es bastante completo sin embargo en muchas ocasiones las empresas necesitan hacer acciones muy especificas las cuales
este sistema por defecto no puede suplir, para ello Akaunting maneja una variedad de aplicaciones a traves de su market place el cual es muy variado
si gustas puedes [Visitar Market Place](https://akaunting.com/apps) todos estas aplicaciones internamente dentro de nuestro sistema de software se llaman modulos los cuales son considerados como aplicaciones independientes dentro de Akaunting.

En caso que deseemos crear nuestras propias aplicaciones sera necesario seguir diferentes pasos que los mismos creadores de Akaunting nos dan para poder hacer un desarrollo ordenado y estructurado [Ver mas informacion sobre los modulos](https://developer.akaunting.com/documentation/modules/).

### Como Crear un api personalizado dentro de Akaunting?

Para este caso vamos a crear un api que nos permita crear una factura dentro de Akaunting.
#### Porque deberia crear un modulo para crear mi propia api?
Para que nuestro desarrollo personalizado no afecte el codigo principal de Akaunting, esto tambien ayuda a que nuestro desarrollo no sea eliminado al ser actualizada nuestra aplicacion.

1. Nuestro primer paso seria crear un nuevo modulo, para esto ejecutamos dentro de nuestro proyecto el siguiente comando:

`php artisan module:make my-blog`

2. Una vez que creamos nuestro modulo dentro de nuestra aplicacion tendremos nuevos archivos generado en la carpeta de modulos, sin embargo estos no estaran disponibles primero debemos instalarlo, para ello ejecutamos el siguiente comando:

`php artisan module:install my-blog 1` el uno hace referencia al id de la compañia en la que queremis instalar nuestra nuevo modulo (aplicacion).

3. Una vez tenemos creado nuestro entorno de trabajo seguro en nuestra aplicacion el siguiente paso seria crear nuestro controlador para nuestra api, para ello ejecutamos el siguiente comando:

`php artisan module:make-controller Api\Factura my-blog` 

[Ver mas informacion sobre creacion de modulos.](https://developer.akaunting.com/documentation/beyond-crud/)
