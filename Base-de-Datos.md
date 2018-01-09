Para crear una tabla en la base de datos se utilizarán las herramientas aportadas por el Framework, en este caso, se aportan varias herramientas concentradas en la carpeta `database` del proyecto.

En este caso, se utilizará una biblioteca de datos ya preparada para poder poner en marcha el proyecto con datos ficticios en la máxima brevedad posible.

Para añadir las tablas a la base de datos, que en este caso se ha optado por una base de datos MySQL se utilizará la herramienta `migrate`

```
$ php artisan migrate
```

Y para añadir datos a las tablas de la base de datos se utilizará la herramienta `db:seed`:
```
$ php artisan db:seed
```