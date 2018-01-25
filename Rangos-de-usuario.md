Cada usuario tiene un rango:

- 0: Usuario normal (Por defecto).
- 1: Usuario premium.
- 2: Administrador.

Planes premium:

- 1: Anual.
- 2: Mensual.
- 3: Gratuito (Por defecto).

La principal funcionalidad del rango es permitir acceder al panel de administración del sitio web.
Ésto es controlado en:

- Menú `/resources/views/menu/header-menu.blade.php`.
- Vista principal de administración `/resources/views/admin.blade.php`.

En este segundo caso se ha optado por ser controlado directamente en la vista para evitar el duplicamiento de código, en un principio debería ser comprobado en cada método.