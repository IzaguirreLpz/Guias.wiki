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

`php artisan module:make-controller Api\Factura my-blog` luego de colocar la ruta junto con el nombre del archivo a generar en este caso el controlador se llamara Factura dentro de la carpeta Api, debemos indicarle el nombre del modulo para este caso el modulo se llama my-blog.

![Imagen del nuevo archivo creado](https://raw.githubusercontent.com/IzaguirreLpz/Guias/main/Capturas/Akaunting%20Factura%20Api.PNG)

[Ver mas informacion sobre creacion de modulos.](https://developer.akaunting.com/documentation/beyond-crud/)

### Ahora si es hora de Programar nuestra Api.

4. Buscamos nuestro archivo de rutas incluida en nuestra aplicacion el nombre del archivo es `\Routes\admin.php` 

5. Agregamos nuestra nueva ruta apuntando a nuestro controlador, sin embargo esta ruta debe pasar por el proceso de auth incluido dentro de Akaunting, para ello hacemos lo siguiente:

 
***
> `<?php

>  use Illuminate\Support\Facades\Route;

>  /**
>   * 'admin' middleware and 'my-blog' prefix applied to all routes (including names)
>   *
>   * @see \App\Providers\Route::register
>   */

>  Route::admin('my-blog', function () {
>     Route::get('/', 'Main@index');
>  });

>  Route::api('my-blog', function ($api) {
>      $api->resource('crearFactura', 'Factura');
>  }); // el Route::api nos ayudara a que nuestra solicitud pase por todos los estandares de seguridad y procesos establecidos por Akaunting para poder usar nuestra aplicacion`
***

_Nuestra ruta para acceder a nuestro api sera: "https://www.nuestrowebsite.com/api/my-blog/crearFactura"_

6. Configuramos nuestro controlador para poder ser usado como Api para ello debemos importar algunas librerias:
`use App\Abstracts\Http\ApiController;`

7. Los detalles de este archivo lo podemos encontrar en el archivo de Factura ejemplo. 
[Archivo Completo Para Crear Factura](https://github.com/IzaguirreLpz/Guias/blob/main/Controller/Api/Factura.php)

### Error 403 al crear un nuevo controlador
Cuando generamos un controlador utilizando el comando
`artisan module:make-controller nombre-controlador my-blog`
al quererlo utilizar este nos muestra un error 403
![Captura de pantalla error 403](https://raw.githubusercontent.com/IzaguirreLpz/Guias/main/Capturas/Web%20capture_1-9-2021_84954_localhost.jpeg)

para solucionar este problemo lo unico que debemos hacer es agregar el constructor al inicio de nuestro controlador

> /**
>     * Instantiate a new controller instance.
>     */
>    public function __construct()
>    {
>        // do nothing but override permissions
>    }
>