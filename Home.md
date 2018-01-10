## 1. Estructura del proyecto.

El proyecto contendrá la siguiente estructura:

### Modelos

 en la carpeta `app/Models`:
  - Cada modelo utilizará el namespace `App\Models;`.
  - Los controladores se basarán en los **modelos**, por tanto, por ejemplo, el método `login()` de `User` se realizará en `UserController`.
  - Para el modelo `User` extendido de Authenticatable se deberá cambiar la siguiente línea:
```
// File: /config/auth.php
    'providers' => [
        'users' => [
            'driver' => 'eloquent',
            'model' => App\Models\User::class,
        ],
```

### Views

Las vistas se dividirán en:
  - Páginas en la carpeta `resources/views/pages`.
  - Items en subcarpetas `resources/views/subcarpeta`.

### Rutas

- Tendrán como nombre model.metodo.
- Seguirá un esquema APIRest, por tanto, las URL se tratarán como modelos y si se desea un usuario en concreto se utilizará:

```
/users/email/email@email.com
/users/id
/users/id/accionAUsuario
```



## 2. Peticiones.

Las peticiones al servidor se harán mediante JSON, por tanto, si se desea realizar una peticion JQuery habrá que indicar:
```
dataType: 'JSON',
data: jsonAPasar
```

Para ello se formará el JSON mediante:
```
JSON.parse(JSON.stringify({'valName1': valName1Value, 'valName2': valName2Value}));
```

El controlador recogerá los datos mediante:
```
$request->input('$request->input('email')')
```
