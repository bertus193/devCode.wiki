Globales:
- Que se envíe una petición `POST` y no `GET` en caso de ser requerido.
- Que el objeto indicado como `id` no exista.

## Editar tutorial

- Que sea un nuevo tutorial:
- Solo debe admitir `new` en la dirección URL.
- El nombre de un tutorial no se puede repetir.
- Los campos no estén vacíos.

## Usuario

Formará parte del controlador `UserController`
- Redirigir al perfil si se ha iniciado sesión (login/registro), o al login en caso contrario.
- Registro
  * Que el email no exista ya en la base de datos.
- Login
  * Que el correo y contraseña sean correctos.
