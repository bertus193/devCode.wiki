## Laravel
Laravel es un framework de código abierto para desarrollar aplicaciones y servicios web con PHP 5 y PHP 7. El objetivo de Laravel es el de ser un framework que permita el uso de una sintaxis refinada y expresiva para crear código de forma sencilla, evitando el “código espagueti” y permitiendo multitud de funcionalidades. Aprovecha todo lo bueno de otros frameworks y utiliza las características de las últimas versiones de PHP.
La mayor parte de su estructura está formada por dependencias, especialmente de Symfony, lo que implica que el desarrollo de Laravel dependa también del desarrollo de sus dependencias.
Alguna de sus características:
- Sistema de ruteo, también RESTful
- Blade, Motor de plantillas
- Eloquent ORM
- Basado en Composer
- Soporte para el caché
- Soporte para MVC
- Usa componentes de Symfony

## Instalación
Inicialmentes empezamos instalando la herramienta **composer** para la administración de dependencias en PHP. Le permite declarar las bibliotecas de las que depende el proyecto y las administrará.
Laravel utiliza Composer para administrar las dependencias. Es por esto que que debemos asegurarnos tenerlo instalado antes de usar Laravel.
```
composer global require "laravel/installer"
```
Una vez instalado laravel podemos empezar a trabajar en nuestro proyecto. Con el siguiente comando crearemos una nueva instalación de laravel en el directorio especificado y que contendrá todas las dependencias necesarias.
```
laravel new DevCode
```
También podemos crear el proyecto con el siguiente comando.
```
composer create-project --prefer-dist laravel/laravel DevCode
```
Para desplegar el proyecto podemos usar el servidor de desarrollo incorporado en PHP con
```
php artisan serve
```
Alternativamente podemos instalar otro servidor a través de la herramienta xampp.

**XAMPP** es un entorno de desarrollo del lenguaje PHP que incluye un servidor web. Ofrece todo lo que necesitas para crear y publicar una página web: un servidor web Apache, la base de datos MariaDB con soporte MySQL, software de desarrollo PHP, y soporte de Perl.

## Bootstrap
Bootstrap es un framework basado en HTML, CSS y JavaScript para crear webs responsive, es decir, 100% adaptables a todo tipo de dispositivos móviles. 
Es una herramienta de código abierto y que gracias a su diseño de 12 columnas conseguimos adaptar nuestro contenido a los distintos tamaños de pantalla. Además soporta las versiones de HTML y CSS, posee un código limpio y optimizado para que tu web cargue lo más rápido posible. Y es compatible con los navegadores más populares como safari, chrome, firefox, explorer y opera.