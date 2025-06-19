La seguridad eta implementada utilizando **Spring Security**.

### Autenticación con JWT

1.  **Inicio de Sesión (`/api/auth/signin`):** El usuario envía sus credenciales. Si son válidas, el `AuthController` utiliza `AuthenticationManager` para autenticarlo.
2.  **Generación de Tokens:** Tras una autenticación exitosa, `JwtUtils` genera dos tokens:
    * **Access Token (JWT):** Un token de corta duración que se envía en la cabecera `Authorization` de cada petición a endpoints protegidos.
    * **Refresh Token:** Un token de larga duración almacenado de forma segura. Se utiliza para obtener un nuevo Access Token cuando el original expira, sin necesidad de que el usuario vuelva a iniciar sesión (`/api/auth/refreshtoken`).
3.  **Cierre de Sesión (`/api/auth/signout`):** El Refresh Token asociado al usuario se elimina de la base de datos, invalidando la sesión de forma efectiva.

### Autorización

La autorización se gestiona a nivel de método en los controladores mediante la anotación `@PreAuthorize`.

* **Acceso General:** La mayoría de los endpoints requieren que el usuario esté autenticado con un rol de `USER` o `ADMIN` (`@PreAuthorize("hasRole('USER') or hasRole('ADMIN')")`).
* **Permisos a Nivel de Proyecto:** Antes de ejecutar cualquier operación dentro de un proyecto (ver tareas, crear etiquetas, etc.), el sistema verifica que el usuario actual sea miembro de dicho proyecto (`hasProjectAccess()`).
* **Permisos de Propietario:** Ciertas acciones críticas, como eliminar un proyecto, modificar sus detalles o gestionar miembros, están restringidas exclusivamente al propietario del proyecto (`project.getOwner().getId().equals(currentUser.getId())`).

### Manejo de Errores de Seguridad

La clase `AuthEntryPointJwt` se encarga de interceptar los errores de autenticación. Si un usuario no autenticado intenta acceder a un recurso protegido, se devuelve una respuesta `401 Unauthorized` en formato JSON, en lugar de la página de login por defecto de Spring.
