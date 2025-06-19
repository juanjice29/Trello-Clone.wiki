¡Bienvenido a la Wiki del proyecto Trello-API!

Esta aplicación es una alternativa a Trello, diseñada para facilitar la colaboración en proyectos. Su objetivo es permitir que los equipos trabajen juntos de manera eficiente, organizando tareas en un entorno que fomente la comunicación y la productividad. Con una interfaz intuitiva, los usuarios pueden gestionar proyectos optimizando el flujo de trabajo y mejorando la visibilidad de las tareas.

Navegación de la Wiki:

[Arquitectura de la Aplicación](https://www.google.com/search?q=%23arquitectura-de-la-aplicaci%C3%B3n)
[Historias de Usuario (HU)](https://www.google.com/search?q=%23historias-de-usuario-hu)
[Modelo de Seguridad](https://www.google.com/search?q=%23modelo-de-seguridad)
[Pruebas](https://www.google.com/search?q=%23pruebas)
Página: Arquitectura de la Aplicación
La aplicación sigue una arquitectura cliente-servidor desacoplada, lo que permite un desarrollo y despliegue independientes del frontend y el backend.

Backend
Framework: Java con Spring Boot.
Seguridad: Spring Security para gestionar la autenticación y autorización.
API: Se expone una API RESTful para que el cliente (frontend) la consuma. Los Controller definen los endpoints disponibles.
Autenticación: Basada en JSON Web Tokens (JWT) con un mecanismo de token de refresco para mantener sesiones seguras y persistentes.
Acceso a Datos: Spring Data JPA (Hibernate) para la persistencia de datos en una base de datos relacional.
Principios:
SOLID: La separación de responsabilidades es visible en la estructura del código:
@Controller: Maneja las peticiones HTTP.
@Service: Contiene la lógica de negocio.
@Repository: Gestiona el acceso a datos.
DRY (Don't Repeat Yourself): Se utilizan métodos privados reutilizables como getCurrentUser() y hasProjectAccess() en los controladores para evitar la duplicación de código.
Frontend
Framework: Angular.
UI/UX: Angular Material para componentes de interfaz de usuario, facilitando la creación de un tablero Kanban interactivo.
Comunicación: Se comunica con el backend a través de peticiones HTTP a la API REST. El frontend es responsable de gestionar los JWT recibidos del backend.