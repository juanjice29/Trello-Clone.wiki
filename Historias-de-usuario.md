Estas historias de usuario definen las funcionalidades de la aplicación desde la perspectiva del usuario final y están directamente extraídas de los endpoints definidos en los controladores.

### Módulo 1: Autenticación y Gestión de Usuarios
*(Basado en `AuthController.java` y `UserController.java`)*

| ID | Como un... | Quiero... | Para poder... |
| :-- | :--- | :--- | :--- |
| **HU-01** | Nuevo usuario | Registrarme en la aplicación con mi nombre, email y contraseña | Crear una cuenta y acceder al sistema. |
| **HU-02** | Usuario registrado | Iniciar sesión con mi nombre de usuario y contraseña | Acceder a mis proyectos y tareas. |
| **HU-03** | Usuario con sesión activa | Mantener mi sesión activa usando un token de refresco | No tener que iniciar sesión repetidamente. |
| **HU-04** | Usuario con sesión activa | Cerrar mi sesión de forma segura | Proteger mi cuenta del acceso no autorizado. |
| **HU-05** | Usuario con sesión activa | Ver mi propia información de perfil | Consultar mis datos personales. |
| **HU-06** | Usuario con sesión activa | Buscar a otros usuarios por su nombre o email | Encontrarlos para añadirlos a mis proyectos. |

### Módulo 2: Gestión de Proyectos
*(Basado en `ProjectController.java`)*

| ID | Como un... | Quiero... | Para poder... |
| :-- | :--- | :--- | :--- |
| **HU-07** | Usuario | Crear un nuevo proyecto con un nombre y descripción | Empezar a organizar mis tareas. Al crearlo, me convierto en el propietario. |
| **HU-08** | Miembro de un proyecto | Ver la lista de todos los proyectos en los que estoy involucrado | Acceder rápidamente a mi trabajo. |
| **HU-09** | Propietario de un proyecto | Editar el nombre, la descripción y el estado de mi proyecto | Mantener la información del proyecto actualizada. |
| **HU-10** | Propietario de un proyecto | Eliminar un proyecto que ya no es necesario | Limpiar mi espacio de trabajo. |
| **HU-11** | Propietario de un proyecto | Añadir otros usuarios como miembros a mi proyecto | Colaborar con mi equipo. |
| **HU-12** | Propietario de un proyecto | Eliminar miembros de mi proyecto | Gestionar el acceso y los permisos del equipo. |
| **HU-13** | Usuario | Buscar proyectos por su nombre en mi lista de proyectos | Encontrar un proyecto específico rápidamente. |

### Módulo 3: Gestión de Tareas (Estilo Kanban)
*(Basado en `TaskController.java`)*

| ID | Como un... | Quiero... | Para poder... |
| :-- | :--- | :--- | :--- |
| **HU-14** | Miembro de un proyecto | Crear una nueva tarea dentro de un proyecto, especificando título, descripción y estado inicial | Registrar el trabajo que necesita ser realizado. |
| **HU-15** | Miembro de un proyecto | Ver todas las tareas de un proyecto organizadas por su estado (To Do, In Progress, Done) | Tener una visión clara del flujo de trabajo (tablero Kanban). |
| **HU-16** | Miembro de un proyecto | Editar los detalles de una tarea (título, descripción, prioridad, fecha de vencimiento) | Actualizar su información a medida que avanza. |
| **HU-17** | Miembro de un proyecto | Asignar una tarea a otro miembro del proyecto | Delegar responsabilidades. |
| **HU-18** | Miembro de un proyecto | Eliminar una tarea que ya no es relevante | Mantener el tablero limpio y enfocado. |
| **HU-19** | Miembro de un proyecto | Mover una tarea entre diferentes columnas de estado (ej. de "To Do" a "In Progress") | Reflejar el progreso del trabajo de forma visual (funcionalidad *drag-and-drop*). |
| **HU-20** | Miembro de un proyecto | Buscar tareas dentro de un proyecto por su título o descripción | Encontrar rápidamente un trabajo específico. |

### Módulo 4: Gestión de Etiquetas
*(Basado en `LabelController.java`)*

| ID | Como un... | Quiero... | Para poder... |
| :-- | :--- | :--- | :--- |
| **HU-21** | Miembro de un proyecto | Crear etiquetas personalizadas con un nombre y un color (ej. "Bug", "Urgente", "Mejora") | Categorizar y priorizar visualmente las tareas. |
| **HU-22** | Miembro de un proyecto | Asignar una o más etiquetas a una tarea | Facilitar la identificación y el filtrado de tareas. |
| **HU-23** | Miembro de un proyecto | Editar el nombre y el color de una etiqueta existente | Corregir o actualizar las categorías. |
| **HU-24** | Miembro de un proyecto | Eliminar una etiqueta que ya no se utiliza | Mantener la lista de etiquetas organizada. |

