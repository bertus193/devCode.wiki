El proyecto una vez descargado se deberán seguir los siguientes pasos:

- Ser copiado en la carpeta donde se situe el `localhost` de la máquina que lo ejecute.
  * Para este primer paso tan solo es necesario copiar la carpeta `/public`, por tanto, si se crea un `link` a dicha carpeta en la carpeta donde se situe el servidor `localhost` será suficiente.
- Ejecutar:
```
$ composer install
```
- Si aparecen los siguientes errores: 
  * `Problema al abrir laravel.log`: Ejecutar: `$ sudo chmod -R 777 ./storage`
- Generar la Key utilizada:
```
$ php artisan key:generate
```

- Configurar la base de datos como indica en el siguiente [enlace](https://github.com/bertus193/devCode/wiki/Base-de-Datos).
- Asegurarnos que la herramienta composer está instalado. Es esencial dado que un proyecto que depende de ciertas librerías desarrolladas por terceros, y a su vez, éstas librerías también dependen de otras, lo que hace Composer en este caso es averiguar que librerías deben instalarse; es decir, resuelve todas las dependencias indirectas y descarga automáticamente la versión correcta de cada paquete.
  * Normalmente estará ubicada en la carpeta `/vendor` dentro del directorio del proyecto. 


Y ya está la web funcionado!

[http://127.0.0.1/devCode/public/index.php](http://127.0.0.1/devCode/public/index.php)

Usuarios de prueba:

- user@example.org - secret
- admin@example.org - secret