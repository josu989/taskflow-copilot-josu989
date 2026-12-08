# Arquitectura de TaskFlow

## Vista general

TaskFlow es una API REST Spring Boot cuya clase de arranque es `TaskflowApiApplication`, ubicada en `src/main/java/com/taskflow/TaskflowApiApplication.java`. El código principal se organiza bajo `src/main/java/com/taskflow/` y separa el transporte HTTP, los casos de uso, el dominio y la persistencia.

Las capas y paquetes principales son:

- `controller`: expone los endpoints REST y traduce solicitudes HTTP a llamadas de aplicación. Las clases principales son `TaskController`, `ProjectController`, `AuthController` e `InfoController`.
- `dto`: define los contratos HTTP. `TaskRequest` y `TaskResponse` son records para entrada y salida de tareas; los DTO de autenticación viven en `dto/auth`.
- `mapper`: convierte DTOs y entidades. `TaskMapper` evita que los controladores expongan directamente `Task`.
- `service`: coordina los casos de uso y las operaciones transaccionales. Incluye `TaskService`, `ProjectService`, `AuthService`, `ReportService` y `JpaUserDetailsService`.
- `model`: contiene las entidades JPA y los tipos del dominio: `Task`, `Project`, `User`, `Role`, `TaskStatus` y `Priority`.
- `repository`: contiene las interfaces Spring Data JPA, como `TaskRepository`, `ProjectRepository` y `UserRepository`.
- `security`: implementa JWT y autorización específica de proyectos mediante `JwtService`, `JwtAuthenticationFilter` y `ProjectSecurity`.
- `config`: configura Spring Security, OpenAPI y la carga inicial de datos mediante clases como `SecurityConfig`, `OpenApiConfig` y `DataSeeder`.
- `advice` y `exception`: centralizan la conversión de errores de aplicación y validación a respuestas HTTP uniformes mediante `GlobalExceptionHandler` y las excepciones del dominio.

Los controladores devuelven DTOs, nunca entidades JPA. La persistencia se realiza mediante repositorios Spring Data, que generan la implementación en tiempo de ejecución a partir de sus interfaces.

## Recorrido de `POST /projects/{projectId}/tasks`

El endpoint se declara en `TaskController`, en `src/main/java/com/taskflow/controller/TaskController.java`. El recorrido completo es el siguiente:

1. **Entrada HTTP y validación.** Spring encuentra el método `TaskController.createTask(...)` por la anotación `@PostMapping("/projects/{projectId}/tasks")`. El `projectId` se obtiene de la ruta y el cuerpo se deserializa a `TaskRequest`, definido en `src/main/java/com/taskflow/dto/TaskRequest.java`. La anotación `@Valid` ejecuta Bean Validation antes de entrar al caso de uso; los errores de formato o campos obligatorios terminan como respuesta 400 mediante `GlobalExceptionHandler`.

2. **Comprobación del proyecto.** El controlador llama a `ProjectService.buscarPorId(projectId)`. Si no existe, lanza `ProjectNotFoundException` y la petición termina con 404. Esta comprobación mantiene explícita la relación entre la URL anidada y el proyecto padre.

3. **Creación en la capa de servicio.** Si el proyecto existe, el controlador llama a `TaskService.crear(request, projectId)`, implementado en `src/main/java/com/taskflow/service/TaskService.java`. El servicio delega la conversión a `TaskMapper.aEntidadNueva(...)`, en `src/main/java/com/taskflow/mapper/TaskMapper.java`.

4. **Construcción del dominio.** `TaskMapper` usa la fábrica `Task.crear(...)`, en `src/main/java/com/taskflow/model/Task.java`, en lugar de construir una tarea nueva con reglas duplicadas. La tarea nace con estado `TODO`, sin id persistido, conserva el `projectId` de la ruta y valida las restricciones de creación, como título válido, proyecto obligatorio y `dueDate` no anterior a la fecha actual.

5. **Persistencia.** `TaskService` llama a `TaskRepository.save(...)`, cuya interfaz está en `src/main/java/com/taskflow/repository/TaskRepository.java`. `TaskRepository` extiende `JpaRepository<Task, Long>`; Hibernate convierte la entidad en una fila de la tabla de tareas y la base de datos genera el id. Las relaciones y columnas se describen con las anotaciones JPA de `Task` y sus entidades relacionadas.

6. **Respuesta.** El controlador recibe la entidad guardada, la convierte con `TaskMapper.aResponse(...)` a `TaskResponse` y devuelve `201 Created`. La cabecera `Location` apunta a `/tasks/{id}`, que es la ruta de lectura del recurso recién creado.

Los errores de negocio que se producen durante la creación suben hasta `GlobalExceptionHandler`: las validaciones de la solicitud y las reglas de creación responden 400, mientras que la ausencia del proyecto responde 404. El controlador no atrapa esas excepciones ni expone la entidad directamente.

## Reglas de negocio

Las reglas propias de una tarea viven en `Task`, en `src/main/java/com/taskflow/model/Task.java`, y deben reutilizarse desde los servicios en vez de copiarse en los controladores. Entre ellas están:

- `Task.crear(...)` crea tareas en `TODO` y rechaza fechas de vencimiento pasadas.
- El título y los campos obligatorios se validan en la creación del dominio y en los DTO con Bean Validation.
- Cambiar una tarea a `DONE` exige que tenga responsable (`assignee`).
- `Task.estaVencida()` considera vencida una tarea con fecha pasada que todavía no está en `DONE`.

`TaskService`, en `src/main/java/com/taskflow/service/TaskService.java`, orquesta estas reglas. Por ejemplo, `cambiarStatus(...)` llama a `Task.setStatus(...)`; si la regla de estado falla, traduce `TaskValidationException` a `TaskStateException`, que `GlobalExceptionHandler` transforma en 422. `ProjectService`, en `src/main/java/com/taskflow/service/ProjectService.java`, coordina las operaciones de proyectos y sus tareas, pero no sustituye las reglas que pertenecen a las entidades.

Las excepciones y su formato HTTP se centralizan en `GlobalExceptionHandler`, en `src/main/java/com/taskflow/advice/GlobalExceptionHandler.java`. La convención general es 400 para validación, 404 para recursos inexistentes, 422 para transiciones de estado inválidas, 409 para usuarios duplicados, 401 para credenciales ausentes o inválidas y 403 para falta de permisos.

## Seguridad con JWT

La cadena de seguridad se configura en `SecurityConfig`, en `src/main/java/com/taskflow/config/SecurityConfig.java`, con sesiones sin estado. El flujo es:

1. `AuthController`, en `src/main/java/com/taskflow/controller/AuthController.java`, expone `POST /auth/register`, `POST /auth/login` y `GET /auth/me`.
2. `AuthService`, en `src/main/java/com/taskflow/service/AuthService.java`, registra usuarios usando BCrypt y autentica el login mediante `AuthenticationManager`.
3. Tras un login correcto, `JwtService`, en `src/main/java/com/taskflow/security/JwtService.java`, firma un token HMAC con el usuario, el rol, la fecha de emisión y la expiración.
4. En cada solicitud posterior, `JwtAuthenticationFilter`, en `src/main/java/com/taskflow/security/JwtAuthenticationFilter.java`, lee `Authorization: Bearer <token>`, valida firma y expiración, carga el usuario mediante `JpaUserDetailsService` y coloca la autenticación en `SecurityContext`.
5. Los controladores y las reglas de método reciben una identidad ya autenticada. Un token ausente o inválido produce 401; una identidad válida sin autorización produce 403.

Son públicos `/auth/**`, `/info`, Swagger, la consola H2 y los recursos estáticos permitidos por `SecurityConfig`. El resto de endpoints requiere autenticación. `JpaUserDetailsService`, en `src/main/java/com/taskflow/service/JpaUserDetailsService.java`, asigna `ROLE_USER` o `ROLE_ADMIN` según el usuario almacenado.

La autorización específica de proyectos está en `ProjectSecurity`, en `src/main/java/com/taskflow/security/ProjectSecurity.java`. El borrado de un proyecto usa `@PreAuthorize`: solo puede hacerlo su propietario o un usuario `ADMIN`. `ProjectController`, en `src/main/java/com/taskflow/controller/ProjectController.java`, obtiene el usuario autenticado para asociar el propietario al crear proyectos. La autenticación JWT protege también las rutas de tareas, incluida la creación bajo un proyecto.

La configuración del secreto y la expiración se encuentra en `src/main/resources/application.yml`; el secreto de producción debe proporcionarse mediante configuración segura, no escribirse en el repositorio. La configuración específica de pruebas está en `src/main/resources/application-test.yml`.

## Organización de los tests

Los tests están bajo `src/test/java/com/taskflow/` y se separan por el nivel de aislamiento:

- `unit`: pruebas sin contexto Spring, con JUnit 5 y Mockito. `TaskServiceTest` verifica la orquestación del servicio; `TaskValidationTest` verifica las reglas de `Task`; `ReportServiceTest` cubre la lógica de reportes.
- `slice`: pruebas acotadas de Spring. `TaskControllerTest` y `ProjectControllerTest` usan `@WebMvcTest` para probar el contrato HTTP y la validación; `TaskRepositoryTest` usa `@DataJpaTest` para probar repositorios y consultas derivadas con una base H2.
- `integration`: pruebas con el contexto completo mediante `@SpringBootTest`. `AuthControllerTest`, `FlujoCompletoE2ETest` y `SecurityRulesTest` cubren autenticación, flujos completos y respuestas 401/403, incluyendo propietario y administrador.
- Integración opcional con PostgreSQL: `TaskRepositoryPostgresIT`, en `src/test/java/com/taskflow/integration/TaskRepositoryPostgresIT.java`, usa Testcontainers. Las pruebas `*IT.java` requieren Docker y no forman parte de `mvn test` normal; se activan con `-Ddocker.tests=true`.

La suite se ejecuta con el perfil de pruebas definido en `src/main/resources/application-test.yml`. Para el trabajo diario, `mvn -q test` ejecuta las pruebas normales sin Docker. El informe y el umbral de cobertura de JaCoCo se aplican al ejecutar `mvn verify`.
