# Arquitectura de TaskFlow

Guía de entrada para entender cómo se organiza la API y cómo fluye una petición desde HTTP hasta la persistencia. El código de producción está bajo `src/main/java/com/taskflow/`; los tests están bajo `src/test/java/com/taskflow/`.

## Capas y paquetes

La aplicación sigue el recorrido `controller → service → repository → model`, con DTOs y mappers en los límites:

- `com.taskflow` contiene el arranque de Spring Boot, en `src/main/java/com/taskflow/TaskflowApiApplication.java`.
- `com.taskflow.controller` adapta HTTP a llamadas de servicio. `TaskController` maneja tareas; `ProjectController` y `AuthController` atienden proyectos y autenticación.
- `com.taskflow.dto` define los contratos de entrada y salida. Por ejemplo, `TaskRequest` y `TaskResponse` separan el JSON de la entidad.
- `com.taskflow.mapper` convierte entre DTOs y dominio. `TaskMapper` hace el mapeo explícito, sin exponer entidades en las respuestas HTTP.
- `com.taskflow.service` coordina casos de uso. `TaskService` usa repositorios y delega las reglas propias de una tarea al modelo.
- `com.taskflow.model` contiene las entidades y el comportamiento del dominio: `Task`, `Project`, `User`, `TaskStatus`, `Priority` y `Role`.
- `com.taskflow.repository` define contratos Spring Data JPA, entre ellos `TaskRepository`. Spring crea sus implementaciones en tiempo de ejecución.
- `com.taskflow.security` contiene la validación del token y autorización basada en datos, mediante `JwtAuthenticationFilter`, `JwtService` y `ProjectSecurity`.
- `com.taskflow.config` reúne configuración transversal y datos iniciales, por ejemplo `SecurityConfig` y `DataSeeder`.
- `com.taskflow.advice` traduce excepciones a respuestas HTTP uniformes mediante `GlobalExceptionHandler`; `com.taskflow.exception` declara excepciones del dominio y de aplicación.

## Recorrido de `POST /projects/{projectId}/tasks`

1. **Seguridad antes del controlador.** Spring Security aplica la cadena configurada por `SecurityConfig`. Como la ruta no es pública, requiere autenticación. `JwtAuthenticationFilter` procesa la cabecera `Authorization: Bearer <token>` antes de que la petición llegue a Spring MVC.
2. **Validación de entrada.** `TaskController.createTask` recibe `projectId` de la ruta y un `TaskRequest` del cuerpo. `@Valid` aplica las restricciones de forma del DTO, como título no vacío y longitud entre 3 y 120, y prioridad obligatoria. El cliente no envía `id`, `status` ni `projectId` en el DTO.
3. **Comprobación del proyecto.** El controlador consulta `ProjectService.buscarPorId(projectId)`. Si no existe, lanza `ProjectNotFoundException`; no se intenta crear la tarea.
4. **Creación del dominio.** `TaskService.crear(request, projectId)` convierte el DTO con `TaskMapper.aEntidadNueva`, que llama a `Task.crear`. La tarea nace sin id y con estado `TODO`; la factoría también rechaza una fecha límite anterior a hoy.
5. **Persistencia.** `TaskService.crear` guarda la entidad con `TaskRepository.save`. Spring Data JPA delega en Hibernate para insertar la entidad en la tabla `tasks`; la base de datos genera el id. `Task` mapea `projectId` a `project_id` y guarda `status` y `priority` como texto.
6. **Respuesta.** Con la entidad persistida, `TaskController.createTask` responde `201 Created`, pone en `Location` la ruta de lectura `/tasks/{id}` y construye el cuerpo con `TaskMapper.aResponse` como `TaskResponse`. La entidad no sale por la API.

Las clases centrales de este recorrido están en `src/main/java/com/taskflow/controller/TaskController.java`, `src/main/java/com/taskflow/service/TaskService.java`, `src/main/java/com/taskflow/mapper/TaskMapper.java`, `src/main/java/com/taskflow/model/Task.java` y `src/main/java/com/taskflow/repository/TaskRepository.java`. Los contratos son `src/main/java/com/taskflow/dto/TaskRequest.java` y `src/main/java/com/taskflow/dto/TaskResponse.java`.

Los errores siguen el mismo flujo: validación del cuerpo o una regla de creación incumplida devuelve 400; proyecto inexistente devuelve 404. `GlobalExceptionHandler`, en `src/main/java/com/taskflow/advice/GlobalExceptionHandler.java`, da formato uniforme a las excepciones atendidas por la aplicación.

## Dónde viven las reglas de negocio

Las invariantes de una tarea viven con sus datos en `Task`, no se duplican en el controlador o el servicio. `Task.crear` fija el estado inicial y rechaza una fecha límite pasada; el constructor de rehidratación valida el título y que exista `projectId`, pero permite leer tareas que ya vencieron. La transición a `DONE` requiere responsable y se valida al cambiar el estado.

`TaskRequest` cubre la validación de forma en la frontera HTTP; `TaskService` orquesta la operación y traduce ciertos errores de transición a `TaskStateException` (422). La existencia del proyecto que acompaña a esta ruta se comprueba en `TaskController` antes de llamar al servicio. Así se distingue validación de entrada, reglas del modelo y coordinación de la petición.

## Seguridad con JWT

`SecurityConfig`, en `src/main/java/com/taskflow/config/SecurityConfig.java`, configura Spring Security como stateless: el servidor no conserva sesión y las rutas protegidas requieren autenticación. Entre las rutas públicas están `/auth/**`, `/info`, Swagger, la consola H2 y los recursos estáticos de la interfaz.

El cliente obtiene un token iniciando sesión en `/auth/login`. `AuthService` autentica las credenciales y `JwtService` firma un JWT con el nombre de usuario como subject y una expiración. En cada petición protegida, `JwtAuthenticationFilter` extrae el Bearer, verifica firma y vigencia con `JwtService`, y carga el usuario mediante `JpaUserDetailsService`; sus autoridades proceden del usuario cargado. La autenticación resultante queda en el contexto de Spring Security para que la cadena permita o rechace la petición.

Una petición protegida sin autenticación válida recibe 401; un usuario autenticado que no tiene permiso recibe 403. Los errores de token se responden en el propio filtro, que corre antes del controlador y de `GlobalExceptionHandler`. Las comprobaciones de permisos que dependen de datos, como dueño de proyecto o rol de administrador al borrar, se expresan con `@PreAuthorize` y `ProjectSecurity`; la ruta de creación de tareas descrita arriba solo exige autenticación.

Las clases principales están en `src/main/java/com/taskflow/security/JwtAuthenticationFilter.java`, `src/main/java/com/taskflow/security/JwtService.java`, `src/main/java/com/taskflow/security/ProjectSecurity.java`, `src/main/java/com/taskflow/service/AuthService.java` y `src/main/java/com/taskflow/service/JpaUserDetailsService.java`.

## Organización de los tests

Los tests se agrupan por alcance bajo `src/test/java/com/taskflow/`:

- `unit/` prueba lógica aislada, normalmente con JUnit y Mockito, sin levantar Spring ni una base de datos. `TaskServiceTest`, en `src/test/java/com/taskflow/unit/TaskServiceTest.java`, comprueba la coordinación del servicio; `TaskValidationTest`, en `src/test/java/com/taskflow/unit/TaskValidationTest.java`, prueba reglas del dominio.
- `slice/` levanta una capa concreta. `TaskControllerTest`, en `src/test/java/com/taskflow/slice/TaskControllerTest.java`, usa `@WebMvcTest` y mocks de los servicios para verificar HTTP, validación y respuestas; `TaskRepositoryTest`, en `src/test/java/com/taskflow/slice/TaskRepositoryTest.java`, usa `@DataJpaTest` con H2 para probar persistencia y consultas.
- `integration/` prueba componentes conectados. `FlujoCompletoE2ETest`, en `src/test/java/com/taskflow/integration/FlujoCompletoE2ETest.java`, y `SecurityRulesTest`, en `src/test/java/com/taskflow/integration/SecurityRulesTest.java`, levantan el contexto con `@SpringBootTest`; el segundo usa tokens reales para comprobar la cadena JWT. `TaskRepositoryPostgresIT`, en `src/test/java/com/taskflow/integration/TaskRepositoryPostgresIT.java`, es una prueba de repositorio con PostgreSQL efímero mediante Testcontainers.

La ejecución habitual `mvn test` corre la suite sin depender de Docker. Maven no incluye `src/test/java/com/taskflow/integration/TaskRepositoryPostgresIT.java` en esa ejecución; requiere Docker y se activa explícitamente con `mvn test -Ddocker.tests=true`.
Las fechas límite se validan en `Task.crear` (`src/main/java/com/taskflow/model/Task.java`).
