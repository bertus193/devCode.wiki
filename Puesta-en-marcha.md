Para la puesta en marcha del proyecto se necesitará configurar la base de datos como se especifica [aquí](https://github.com/bertus193/devCode/wiki/Base-de-Datos).

Se deberá copiar el proyecto a la ruta localhost predeterminada del sistema (o la carpeta `/public/` linkeada).

Una vez configurada, se migrará la base de datos mediante el comando

```
$ php artisan migrate
```

Y se rellenarán las tablas con los datos correspondientes:
```
$ php artisan db:seed
```

Y ya está la web funcionado!

[http://127.0.0.1/devCode/public/index.php](http://127.0.0.1/devCode/public/index.php)