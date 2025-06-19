La calidad y la fiabilidad del código backend se aseguran mediante la implementación de pruebas unitarias.

### Enfoque de Pruebas

* **Alcance:** Las pruebas unitarias se han centrado en la capa de **Servicios (`@Service`)** y **Controladores (`@Controller`)** del backend.
* **Objetivo:**
    * **Servicios:** Validar que la lógica de negocio funcione como se espera (ej. cálculos, validaciones, interacciones complejas).
    * **Controladores:** Asegurar que los endpoints respondan correctamente a las peticiones HTTP, gestionen los datos de entrada y devuelvan los códigos de estado y las respuestas adecuadas.
* **Herramientas:** Se utilizaron frameworks estándar del ecosistema Java/Spring como:
    * **JUnit 5:** Para la estructura y ejecución de las pruebas.
    * **Mockito:** Para crear *mocks* (objetos simulados) de las dependencias (ej. simular un repositorio para probar un servicio sin acceder a la base de datos).
    * **MockMvc:** Para realizar pruebas de los controladores simulando peticiones HTTP.
