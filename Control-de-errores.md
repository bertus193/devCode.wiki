Globales:
- Que se envíe una petición `POST` y no `GET` en caso de ser requerido.

## Editar tutorial

- Que sea un nuevo tutorial:
  - Solo debe admitir `new`.
- Que el tutorial indicado como `id` no exista.

## Usuario

Formará parte del controlador `UserController`
- Redirigir al perfil si se ha iniciado sesión (login/registro), o al login en caso contrario.
- Registro

  - Que el email no exista ya en la base de datos.
- Login
  - Que el correo y contraseña sean correctos.
