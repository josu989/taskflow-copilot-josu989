# Copilot CLI Session

> [!NOTE]
> - **Session ID:** `12b5e823-f3fc-4bed-8e2d-137fada7ebe3`  
> - **Started:** 8/12/2026, 6:14:07 p.m.  
> - **Duration:** 28s  
> - **Exported:** 8/12/2026, 6:14:36 p.m.  

---

<sub>2s</sub>

### Warning

MCP servers: 2 still pending (taskflow, playwright). Open /mcp for details.

---

<sub>2s</sub>

### User

Revisa semana3/proyecto-final.diff contra la especificación specs/\<feature>.md.

---

<sub>5s</sub>

### `glob`

**semana3/proyecto-final.diff**

`"semana3/proyecto-final.diff"`

```
C:\Users\josu\taskflow-copilot-josu989\semana3\proyecto-final.diff

[cost: 1% used · $0.30 left]
```


---

<sub>5s</sub>

### `glob`

**specs/\*.md**

`"specs/*.md"`

<details>
<summary>5 matches</summary>

```
C:\Users\josu\taskflow-copilot-josu989\specs\unassigned.md
C:\Users\josu\taskflow-copilot-josu989\specs\summary.md
C:\Users\josu\taskflow-copilot-josu989\specs\overdue.md
C:\Users\josu\taskflow-copilot-josu989\specs\assignee.md

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>5s</sub>

### `rg`

**feature|proyecto-final|semana3**

`"feature|proyecto-final|semana3"`

<details>
<summary>11 matches</summary>

```
C:\Users\josu\taskflow-copilot-josu989\specs\assignee.md
C:\Users\josu\taskflow-copilot-josu989\semana3\sesion-implementacion.md
C:\Users\josu\taskflow-copilot-josu989\evidencia\dia4\revision.md
C:\Users\josu\taskflow-copilot-josu989\evidencia\dia4\summary-sesion.md
C:\Users\josu\taskflow-copilot-josu989\evidencia\dia4\revisor-no-edita.md
C:\Users\josu\taskflow-copilot-josu989\evidencia\dia4\verificar-sesion.md
C:\Users\josu\taskflow-copilot-josu989\evidencia\dia3\integrador.md
C:\Users\josu\taskflow-copilot-josu989\evidencia\dia4\tester-sesion.md
C:\Users\josu\taskflow-copilot-josu989\src\main\java\com\taskflow\controller\InfoController.java
C:\Users\josu\taskflow-copilot-josu989\evidencia\dia3\playwright.md

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>7s</sub>

### `view`

**view the file at C:\\Users\\josu\\taskflow-copilot-josu989\\semana3\\proyecto-final.diff.**

`C:\Users\josu\taskflow-copilot-josu989\semana3\proyecto-final.diff (lines 1-end)`

<details>
<summary>264 lines</summary>

```diff
diff --git a/src/main/java/com/taskflow/controller/TaskController.java b/src/main/java/com/taskflow/controller/TaskController.java
index d7353a9..34687e8 100644
--- a/src/main/java/com/taskflow/controller/TaskController.java
+++ b/src/main/java/com/taskflow/controller/TaskController.java
@@ -2,6 +2,7 @@ package com.taskflow.controller;
 
 import com.taskflow.dto.TaskRequest;
 import com.taskflow.dto.TaskResponse;
+import com.taskflow.dto.TaskAssigneeUpdateRequest;
 import com.taskflow.dto.TaskStatusUpdateRequest;
 import com.taskflow.exception.ProjectNotFoundException;
 import com.taskflow.exception.TaskNotFoundException;
@@ -151,4 +152,19 @@ public class TaskController {
         Task actualizada = taskService.cambiarStatus(id, request.status());
         return TaskMapper.aResponse(actualizada);
     }
+
+    /**
+     * PATCH /tasks/{id}/assignee — cambia solo el responsable. 200 con TaskResponse; 404 si no
+     * existe; 422 si la tarea ya está DONE.
+     */
+    @Operation(summary = "Cambia el responsable de una tarea",
+            description = "Asigna un responsable a una tarea que no esté DONE. 404 si no existe y 422 si está terminada.")
+    @PatchMapping("/tasks/{id}/assignee")
+    public TaskResponse patchAssignee(@PathVariable("id") Long id,
+                                      @Valid @RequestBody TaskAssigneeUpdateRequest request) {
+        Task tarea = taskService.buscarPorId(id)
+                .orElseThrow(() -> new TaskNotFoundException(id));
+        Task actualizada = taskService.reasignar(tarea, request.assigneeId());
+        return TaskMapper.aResponse(actualizada);
+    }
 }
diff --git a/src/main/java/com/taskflow/dto/TaskAssigneeUpdateRequest.java b/src/main/java/com/taskflow/dto/TaskAssigneeUpdateRequest.java
new file mode 100644
index 0000000..aac816d
--- /dev/null
+++ b/src/main/java/com/taskflow/dto/TaskAssigneeUpdateRequest.java
@@ -0,0 +1,16 @@
+package com.taskflow.dto;
+
+import jakarta.validation.constraints.NotNull;
+import jakarta.validation.constraints.Positive;
+
+/**
+ * TaskAssigneeUpdateRequest — el cuerpo del PATCH /tasks/{id}/assignee. El único campo que este
+ * endpoint puede cambiar es el responsable.
+ */
+public record TaskAssigneeUpdateRequest(
+
+        @NotNull(message = "El responsable es obligatorio.")
+        @Positive(message = "El responsable debe ser mayor que cero.")
+        Long assigneeId
+) {
+}
diff --git a/src/main/java/com/taskflow/service/TaskService.java b/src/main/java/com/taskflow/service/TaskService.java
index b49a2d2..398e3b6 100644
--- a/src/main/java/com/taskflow/service/TaskService.java
+++ b/src/main/java/com/taskflow/service/TaskService.java
@@ -86,6 +86,17 @@ public class TaskService {
         return repository.save(task);
     }
 
+    /**
+     * Cambia el responsable de una tarea ya encontrada. Una tarea DONE conserva a quien la terminó.
+     */
+    public Task reasignar(Task tarea, Long assigneeId) {
+        if (tarea.getStatus() == TaskStatus.DONE) {
+            throw new TaskStateException("No se puede reasignar una tarea terminada.");
+        }
+        tarea.setAssigneeId(assigneeId);
+        return repository.save(tarea);
+    }
+
     /**
      * Completa una tarea (la pasa a DONE). DELEGA en cambiarStatus(id, DONE): un
      * solo camino para "cambiar de estado", que además hereda la traducción a 422.
diff --git a/src/test/java/com/taskflow/slice/ReasignarTareaControllerTest.java b/src/test/java/com/taskflow/slice/ReasignarTareaControllerTest.java
new file mode 100644
index 0000000..d91b74a
--- /dev/null
+++ b/src/test/java/com/taskflow/slice/ReasignarTareaControllerTest.java
@@ -0,0 +1,117 @@
+package com.taskflow.slice;
+
+import com.taskflow.controller.TaskController;
+import com.taskflow.dto.TaskResponse;
+import com.taskflow.exception.TaskNotFoundException;
+import com.taskflow.exception.TaskStateException;
+import com.taskflow.exception.TaskValidationException;
+import com.taskflow.model.Priority;
+import com.taskflow.model.Task;
+import com.taskflow.model.TaskStatus;
+import com.taskflow.security.JwtAuthenticationFilter;
+import com.taskflow.service.ProjectService;
+import com.taskflow.service.TaskService;
+import org.junit.jupiter.api.Test;
+import org.springframework.beans.factory.annotation.Autowired;
+import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
+import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
+import org.springframework.http.MediaType;
+import org.springframework.test.context.bean.override.mockito.MockitoBean;
+import org.springframework.test.web.servlet.MockMvc;
+
+import java.util.Optional;
+
+import static org.mockito.ArgumentMatchers.any;
+import static org.mockito.ArgumentMatchers.eq;
+import static org.mockito.Mockito.doThrow;
+import static org.mockito.Mockito.never;
+import static org.mockito.Mockito.verify;
+import static org.mockito.Mockito.when;
+import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.patch;
+import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
+import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;
+
+/** Slice web de PATCH /tasks/{id}/assignee: contrato HTTP y validación del request. */
+@WebMvcTest(TaskController.class)
+@AutoConfigureMockMvc(addFilters = false)
+class ReasignarTareaControllerTest {
+
+    @Autowired
+    private MockMvc mockMvc;
+
+    @MockitoBean
+    private TaskService taskService;
+
+    @MockitoBean
+    private ProjectService projectService;
+
+    @MockitoBean
+    private JwtAuthenticationFilter jwtAuthenticationFilter;
+
+    @Test
+    void patchAssignee_existente_devuelve200ConLaTareaActualizada() throws Exception {
+        Task tarea = tarea(4L, TaskStatus.TODO, null);
+        Task actualizada = tarea(4L, TaskStatus.TODO, 2L);
+        when(taskService.buscarPorId(4L)).thenReturn(Optional.of(tarea));
+        when(taskService.reasignar(tarea, 2L)).thenReturn(actualizada);
+
+        mockMvc.perform(patch("/tasks/4/assignee")
+                        .contentType(MediaType.APPLICATION_JSON)
+                        .content("{\"assigneeId\":2}"))
+                .andExpect(status().isOk())
+                .andExpect(jsonPath("$.id").value(4))
+                .andExpect(jsonPath("$.title").value("Tarea 4"))
+                .andExpect(jsonPath("$.description").value("desc"))
+                .andExpect(jsonPath("$.status").value("TODO"))
+                .andExpect(jsonPath("$.priority").value("MED"))
+                .andExpect(jsonPath("$.projectId").value(1))
+                .andExpect(jsonPath("$.assigneeId").value(2))
+                .andExpect(jsonPath("$.dueDate").doesNotExist());
+    }
+
+    @Test
+    void patchAssignee_done_devuelve422() throws Exception {
+        Task tarea = tarea(2L, TaskStatus.DONE, 1L);
+        when(taskService.buscarPorId(2L)).thenReturn(Optional.of(tarea));
+        doThrow(new TaskStateException("No se puede reasignar una tarea terminada."))
+                .when(taskService).reasignar(tarea, 3L);
+
+        mockMvc.perform(patch("/tasks/2/assignee")
+                        .contentType(MediaType.APPLICATION_JSON)
+                        .content("{\"assigneeId\":3}"))
+                .andExpect(status().isUnprocessableEntity())
+                .andExpect(jsonPath("$.status").value(422))
+                .andExpect(jsonPath("$.message").value("No se puede reasignar una tarea terminada."));
+    }
+
+    @Test
+    void patchAssignee_tareaInexistente_devuelve404() throws Exception {
+        when(taskService.buscarPorId(99L)).thenReturn(Optional.empty());
+
+        mockMvc.perform(patch("/tasks/99/assignee")
+                        .contentType(MediaType.APPLICATION_JSON)
+                        .content("{\"assigneeId\":2}"))
+                .andExpect(status().isNotFound())
+                .andExpect(jsonPath("$.status").value(404));
+    }
+
+    @Test
+    void patchAssignee_cuerpoVacio_devuelve400YNoReasigna() throws Exception {
+        mockMvc.perform(patch("/tasks/6/assignee")
+                        .contentType(MediaType.APPLICATION_JSON)
+                        .content("{}"))
+                .andExpect(status().isBadRequest())
+                .andExpect(jsonPath("$.status").value(400))
+                .andExpect(jsonPath("$.errors[0]").value("assigneeId: El responsable es obligatorio."));
+
+        verify(taskService, never()).reasignar(any(Task.class), eq(2L));
+    }
+
+    private Task tarea(Long id, TaskStatus status, Long assigneeId) {
+        try {
+            return new Task(id, "Tarea " + id, "desc", status, Priority.MED, 1L, assigneeId, null);
+        } catch (TaskValidationException e) {
+            throw new IllegalStateException("dato de prueba inválido", e);
+        }
+    }
+}
diff --git a/src/test/java/com/taskflow/unit/ReasignarTareaServiceTest.java b/src/test/java/com/taskflow/unit/ReasignarTareaServiceTest.java
new file mode 100644
index 0000000..258b4ec
--- /dev/null
+++ b/src/test/java/com/taskflow/unit/ReasignarTareaServiceTest.java
@@ -0,0 +1,60 @@
+package com.taskflow.unit;
+
+import com.taskflow.exception.TaskStateException;
+import com.taskflow.exception.TaskValidationException;
+import com.taskflow.model.Priority;
+import com.taskflow.model.Task;
+import com.taskflow.model.TaskStatus;
+import com.taskflow.repository.TaskRepository;
+import com.taskflow.service.TaskService;
+import org.junit.jupiter.api.Test;
+import org.junit.jupiter.api.extension.ExtendWith;
+import org.mockito.ArgumentCaptor;
+import org.mockito.InjectMocks;
+import org.mockito.Mock;
+import org.mockito.junit.jupiter.MockitoExtension;
+
+import static org.junit.jupiter.api.Assertions.assertEquals;
+import static org.junit.jupiter.api.Assertions.assertThrows;
+import static org.mockito.ArgumentMatchers.any;
+import static org.mockito.Mockito.never;
+import static org.mockito.Mockito.verify;
+import static org.mockito.Mockito.when;
+
+/** Unit de TaskService.reasignar: prueba la mutación y la regla de tareas terminadas. */
+@ExtendWith(MockitoExtension.class)
+class ReasignarTareaServiceTest {
+
+    @Mock
+    private TaskRepository repository;
+
+    @InjectMocks
+    private TaskService service;
+
+    @Test
+    void reasignar_todoSinResponsable_guardaElResponsablePedido() throws TaskValidationException {
+        Task tarea = tarea(1L, TaskStatus.TODO, null);
+        when(repository.save(any(Task.class))).thenAnswer(invocation -> invocation.getArgument(0));
+
+        service.reasignar(tarea, 2L);
+
+        ArgumentCaptor<Task> captor = ArgumentCaptor.forClass(Task.class);
+        verify(repository).save(captor.capture());
+        assertEquals(2L, captor.getValue().getAssigneeId());
+    }
+
+    @Test
+    void reasignar_done_lanzaTaskStateExceptionYNoGuarda() throws TaskValidationException {
+        Task tarea = tarea(2L, TaskStatus.DONE, 1L);
+
+        TaskStateException exception = assertThrows(TaskStateException.class,
+                () -> service.reasignar(tarea, 2L));
+
+        assertEquals("No se puede reasignar una tarea terminada.", exception.getMessage());
+        verify(repository, never()).save(any(Task.class));
+    }
+
+    private Task tarea(Long id, TaskStatus status, Long assigneeId) throws TaskValidationException {
+        return new Task(id, "Tarea " + id, "desc", status, Priority.MED, 1L, assigneeId, null);
+    }
+}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>10s</sub>

### `view`

**view the file at C:\\Users\\josu\\taskflow-copilot-josu989\\specs\\assignee.md.**

`C:\Users\josu\taskflow-copilot-josu989\specs\assignee.md (lines 1-end)`

<details>
<summary>74 lines</summary>

````
# Especificación — `PATCH /tasks/{id}/assignee`

## Qué

Un endpoint que cambia **solo** el responsable de una tarea. Hoy la única forma es `PUT /tasks/{id}`,
que obliga a mandar la tarea completa (título, prioridad, fecha…) para tocar un campo. Es el mismo
razonamiento de `PATCH /tasks/{id}/status`: un DTO chico por operación.

```
PATCH /tasks/4/assignee
Authorization: Bearer <token>
Content-Type: application/json

{ "assigneeId": 2 }
```

## Reglas

1. La tarea no existe → **`404`** con el `ErrorResponse` uniforme (`TaskNotFoundException`), resuelto
   **como en la ruta vecina** `GET /tasks/{id}`:
   `taskService.buscarPorId(id).orElseThrow(() -> new TaskNotFoundException(id))`.
2. La tarea está `DONE` → **`422`** con el `ErrorResponse` uniforme y el mensaje
   `No se puede reasignar una tarea terminada.`. Se lanza `TaskStateException`, la misma que usa
   `cambiarStatus` para su 422. Una tarea terminada conserva a quien la terminó.
3. El cuerpo no trae `assigneeId`, lo trae en `null` o trae un número menor que 1 → **`400`** por
   Bean Validation (`@NotNull` y `@Positive` en el DTO, `@Valid` en el controller). El
   `GlobalExceptionHandler` ya responde ese 400 con el detalle por campo en `errors`.
4. En cualquier otro caso: se asigna el responsable con `Task.setAssigneeId`, se guarda con el
   repositorio y responde **`200`** con el `TaskResponse` actualizado (vía `TaskMapper.aResponse`).
5. Seguridad: igual que el resto de `/tasks` (sin token → `401`). No cambies `SecurityConfig`.

**Fuera de alcance** (no lo implementes aunque parezca buena idea):

- Comprobar que el usuario `assigneeId` existe. Exigiría inyectar `UserRepository` en `TaskService`,
  y los tests existentes de `TaskService` no lo conocen.
- Quitar el responsable (`assigneeId: null`). Hoy es un 400 a propósito.

## Dónde

- DTO de entrada nuevo en `com.taskflow.dto`:
  `public record TaskAssigneeUpdateRequest(@NotNull @Positive Long assigneeId)`, con su Javadoc, en la
  misma forma que `TaskStatusUpdateRequest`.
- **Sin mapper nuevo**: la respuesta es el `TaskResponse` de siempre.
- Método nuevo en `TaskService`: `public Task reasignar(Task tarea, Long assigneeId)`. Recibe la
  tarea **ya encontrada** (el 404 lo resuelve el controller) y lanza `TaskStateException` si está
  `DONE`.
- Endpoint nuevo en `TaskController`: `@PatchMapping("/tasks/{id}/assignee")`, con
  `@PathVariable("id") Long id` y `@Valid @RequestBody TaskAssigneeUpdateRequest request`.

## Tests que deben existir al terminar

Los dos en **clases nuevas** (las que ya existen no se tocan):

- **Unit** `src/test/java/com/taskflow/unit/ReasignarTareaServiceTest.java`, con
  `@Mock TaskRepository` e `@InjectMocks TaskService`:
  - tarea `TODO` sin responsable → se llama a `save` con la tarea ya con el `assigneeId` pedido
    (compruébalo con `ArgumentCaptor`, no con lo que devuelve el mock de `save`);
  - tarea `DONE` → `TaskStateException` y `save` **nunca** se llama.
- **Slice** `src/test/java/com/taskflow/slice/ReasignarTareaControllerTest.java`, con
  `@WebMvcTest(TaskController.class)`, `@AutoConfigureMockMvc(addFilters = false)` y `@MockitoBean`
  de `TaskService`, `ProjectService` y `JwtAuthenticationFilter`:
  - `200` y `$.assigneeId` = el pedido;
  - `422` cuando `reasignar` lanza `TaskStateException`;
  - `404` cuando `buscarPorId` devuelve `Optional.empty()`;
  - `400` con el cuerpo `{}`, y `reasignar` **nunca** se llama (`verify(taskService, never())`).

## Resultado esperado con la semilla

Con la app recién arrancada con el perfil `h2` y el token de `ana`, **en este orden** (el paso 3
depende del 1):

| # | Petición | Resultado |
|---|---|---|
| 1 | `PATCH /tasks/4/assignee` con `{"assigneeId": 2}` | `200`, `assigneeId` = 2 (la tarea 4 no tenía responsable) |
| 2 | `GET /tasks/4` | `assigneeId` = 2: se guardó, no solo se respondió |
| 3 | `PATCH /tasks/4/status` con `{"status": "DONE"}` | `200`. Antes del paso 1 respondía `422` («sin responsable»): la regla de `Task.setStatus` ahora deja pasar |
| 4 | `PATCH /tasks/2/assignee` con `{"assigneeId": 3}` | `422` con `message` = `No se puede reasignar una tarea terminada.` (la 2 es `DONE`) |
| 5 | `PATCH /tasks/99/assignee` con `{"assigneeId": 2}` | `404` |
| 6 | `PATCH /tasks/6/assignee` con `{}` | `400`, y en `errors` aparece `assigneeId` |
| 7 | `PATCH /tasks/6/assignee` con `{"assigneeId": 0}` | `400` |
| 8 | el paso 1 sin token | `401` |

## Restricciones para el agente

- No modifiques, borres ni desactives ningún test existente.
- No toques archivos fuera de `TaskAssigneeUpdateRequest.java` (nuevo), `TaskService.java`,
  `TaskController.java` y las dos clases de test nuevas.
- Al terminar, `mvn -q test` tiene que pasar completo.

El pull request del proyecto final lleva además `semana3/`, `.github/skills/verificar-taskflow/casos-assignee.ps1`
y una línea nueva en `verificar.ps1`. Esos archivos los agregas tú en el proceso (PF-2 a PF-7 de la guía),
no el agente: no cuentan contra esta restricción.


[cost: 1% used · $0.30 left]
````

</details>


---

<sub>10s</sub>

### `view`

**view the file at C:\\Users\\josu\\taskflow-copilot-josu989\\src\\main\\java\\com\\taskflow\\controller\\TaskController.java.**

`C:\Users\josu\taskflow-copilot-josu989\src\main\java\com\taskflow\controller\TaskController.java (lines 1-end)`

<details>
<summary>157 lines</summary>

```
package com.taskflow.controller;

import com.taskflow.dto.TaskRequest;
import com.taskflow.dto.TaskResponse;
import com.taskflow.dto.TaskAssigneeUpdateRequest;
import com.taskflow.dto.TaskStatusUpdateRequest;
import com.taskflow.exception.ProjectNotFoundException;
import com.taskflow.exception.TaskNotFoundException;
import com.taskflow.exception.TaskValidationException;
import com.taskflow.mapper.TaskMapper;
import com.taskflow.model.Priority;
import com.taskflow.model.Task;
import com.taskflow.model.TaskStatus;
import com.taskflow.service.ProjectService;
import com.taskflow.service.TaskService;
import io.swagger.v3.oas.annotations.Operation;
import io.swagger.v3.oas.annotations.tags.Tag;
import jakarta.validation.Valid;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.DeleteMapping;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.PutMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.servlet.support.ServletUriComponentsBuilder;

import java.net.URI;
import java.util.List;

/**
 * TaskController — la PUERTA HTTP de las tareas: CRUD completo, y la entidad Task NO sale por la
 * puerta: toda firma habla en DTOs (TaskRequest / TaskResponse).
 *
 * Contrato de responsabilidades: el controller traduce HTTP <-> dominio y delega. Además de
 * TaskService, inyecta ProjectService para el cableo Task↔Project (validar que el
 * proyecto exista al crear una tarea bajo su path).
 *
 * La checked TaskValidationException se declara con throws y SUBE al GlobalExceptionHandler (que la
 * mapea a 400). No se atrapa aquí porque tiene un handler global esperándola: una excepción se
 * maneja en la capa que PUEDE hacer algo con ella, y ésa es el advice.
 */
@RestController
@Tag(name = "Tasks", description = "CRUD de tareas: crear bajo un proyecto, leer, reemplazar, cambiar estado y borrar.")
public class TaskController {

    private final TaskService taskService;
    private final ProjectService projectService;

    public TaskController(TaskService taskService, ProjectService projectService) {
        this.taskService = taskService;
        this.projectService = projectService;
    }

    /** GET /tasks — todas o filtradas por ?status= / ?priority=. Devuelve TaskResponse. */
    @Operation(summary = "Lista tareas",
            description = "Todas las tareas, o filtradas por ?status= / ?priority=. Devuelve TaskResponse.")
    @GetMapping("/tasks")
    public List<TaskResponse> getTasks(
            @RequestParam(name = "status", required = false) TaskStatus status,
            @RequestParam(name = "priority", required = false) Priority priority) {
        List<Task> tareas;
        if (status != null) {
            tareas = taskService.porEstado(status);
        } else if (priority != null) {                 // mismo patrón que ?status=
            tareas = taskService.porPrioridad(priority);
        } else {
            tareas = taskService.listar();
        }
        return tareas.stream().map(TaskMapper::aResponse).toList();
    }

    /** GET /tasks/overdue — tareas vencidas de todos los proyectos, la más vencida primero. */
    @Operation(summary = "Lista tareas vencidas",
            description = "Tareas con fecha pasada que no están DONE (Task.estaVencida()), por dueDate ascendente.")
    @GetMapping("/tasks/overdue")
    public List<TaskResponse> getOverdueTasks() {
        return taskService.vencidas().stream().map(TaskMapper::aResponse).toList();
    }

    /** GET /tasks/unassigned — tareas sin responsable, por dueDate ascendente y sin fecha al final. */
    @Operation(summary = "Lista tareas sin responsable",
            description = "Tareas con assigneeId null en cualquier estado, por dueDate ascendente; las sin fecha al final.")
    @GetMapping("/tasks/unassigned")
    public List<TaskResponse> getUnassignedTasks() {
        return taskService.sinResponsable().stream().map(TaskMapper::aResponse).toList();
    }

    /** GET /tasks/{id} — 200 con TaskResponse, o 404 uniforme (orElseThrow -> advice). */
    @Operation(summary = "Obtiene una tarea por id",
            description = "200 con el TaskResponse; 404 uniforme si el id no existe.")
    @GetMapping("/tasks/{id}")
    public TaskResponse getTaskPorId(@PathVariable("id") Long id) {
        Task task = taskService.buscarPorId(id)
                .orElseThrow(() -> new TaskNotFoundException(id));
        return TaskMapper.aResponse(task);
    }

    /**
     * POST /projects/{projectId}/tasks — crea una tarea bajo un proyecto. 201 + header Location
     * apuntando a donde el recurso SE LEE (/tasks/{id}), no a la URL de creación. @Valid dispara Bean
     * Validation (400 si falla). Cableo: si el proyecto no existe -> 404 (ProjectNotFoundException).
     */
    @Operation(summary = "Crea una tarea dentro de un proyecto",
            description = "El proyecto debe existir (404 si no). La tarea nace en estado TODO.")
    @PostMapping("/projects/{projectId}/tasks")
    public ResponseEntity<TaskResponse> createTask(@PathVariable("projectId") Long projectId,
                                                   @Valid @RequestBody TaskRequest request)
            throws TaskValidationException {
        projectService.buscarPorId(projectId)
                .orElseThrow(() -> new ProjectNotFoundException(projectId));
        Task creada = taskService.crear(request, projectId);
        URI location = ServletUriComponentsBuilder.fromCurrentContextPath()
                .path("/tasks/{id}")
                .buildAndExpand(creada.getId())
                .toUri();
        return ResponseEntity.created(location).body(TaskMapper.aResponse(creada));
    }

    /** PUT /tasks/{id} — reemplazo COMPLETO. 200 con TaskResponse; 404 si no existe. */
    @Operation(summary = "Reemplaza una tarea por completo",
            description = "Semántica PUT: conserva id, status y projectId; el resto viene del cuerpo.")
    @PutMapping("/tasks/{id}")
    public TaskResponse updateTask(@PathVariable("id") Long id,
                                   @Valid @RequestBody TaskRequest request)
            throws TaskValidationException {
        Task actualizada = taskService.reemplazar(id, request);
        return TaskMapper.aResponse(actualizada);
    }

    /** DELETE /tasks/{id} — 204 No Content; 404 uniforme si no existe (advice). */
    @Operation(summary = "Borra una tarea",
            description = "204 No Content; 404 uniforme si la tarea no existe.")
    @DeleteMapping("/tasks/{id}")
    public ResponseEntity<Void> deleteTask(@PathVariable("id") Long id) {
        taskService.eliminar(id);
        return ResponseEntity.noContent().build();
    }

    /**
     * PATCH /tasks/{id}/status — cambia SOLO el estado. 200 con TaskResponse; 404 si no existe; y
     * 422 si la regla de estado lo prohíbe (DONE sin assignee), vía TaskStateException.
     */
    @Operation(summary = "Cambia el estado de una tarea",
            description = "TODO/IN_PROGRESS/DONE. Pasar a DONE sin responsable responde 422.")
    @PatchMapping("/tasks/{id}/status")
    public TaskResponse patchStatus(@PathVariable("id") Long id,
                                    @Valid @RequestBody TaskStatusUpdateRequest request) {
        Task actualizada = taskService.cambiarStatus(id, request.status());
        return TaskMapper.aResponse(actualizada);
    }

    /**
     * PATCH /tasks/{id}/assignee — cambia solo el responsable. 200 con TaskResponse; 404 si no
     * existe; 422 si la tarea ya está DONE.
     */
    @Operation(summary = "Cambia el responsable de una tarea",
            description = "Asigna un responsable a una tarea que no esté DONE. 404 si no existe y 422 si está terminada.")
    @PatchMapping("/tasks/{id}/assignee")
    public TaskResponse patchAssignee(@PathVariable("id") Long id,
                                      @Valid @RequestBody TaskAssigneeUpdateRequest request) {
        Task tarea = taskService.buscarPorId(id)
                .orElseThrow(() -> new TaskNotFoundException(id));
        Task actualizada = taskService.reasignar(tarea, request.assigneeId());
        return TaskMapper.aResponse(actualizada);
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>10s</sub>

### `view`

**view the file at C:\\Users\\josu\\taskflow-copilot-josu989\\src\\main\\java\\com\\taskflow\\dto\\TaskAssigneeUpdateRequest.java.**

`C:\Users\josu\taskflow-copilot-josu989\src\main\java\com\taskflow\dto\TaskAssigneeUpdateRequest.java (lines 1-end)`

<details>
<summary>14 lines</summary>

```
package com.taskflow.dto;

import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Positive;

/**
 * TaskAssigneeUpdateRequest — el cuerpo del PATCH /tasks/{id}/assignee. El único campo que este
 * endpoint puede cambiar es el responsable.
 */
public record TaskAssigneeUpdateRequest(

        @NotNull(message = "El responsable es obligatorio.")
        @Positive(message = "El responsable debe ser mayor que cero.")
        Long assigneeId
) {
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>10s</sub>

### `view`

**view the file at C:\\Users\\josu\\taskflow-copilot-josu989\\src\\main\\java\\com\\taskflow\\service\\TaskService.java.**

`C:\Users\josu\taskflow-copilot-josu989\src\main\java\com\taskflow\service\TaskService.java (lines 1-end)`

<details>
<summary>143 lines</summary>

```
package com.taskflow.service;

import com.taskflow.dto.TaskRequest;
import com.taskflow.exception.TaskNotFoundException;
import com.taskflow.exception.TaskStateException;
import com.taskflow.exception.TaskValidationException;
import com.taskflow.mapper.TaskMapper;
import com.taskflow.model.Priority;
import com.taskflow.model.Task;
import com.taskflow.model.TaskStatus;
import com.taskflow.repository.TaskRepository;
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Optional;

/**
 * TaskService — la capa de negocio de las tareas. Orquesta; las reglas viven en Task (título 3-120,
 * projectId obligatorio, dueDate no en el pasado al crear, no DONE sin assignee).
 *
 * Piezas clave:
 *   - crear(...) recibe el projectId del PATH (no un id fijo) y arma la entidad con el TaskMapper
 *     (que pasa por la factory Task.crear).
 *   - reemplazar (PUT), eliminar (DELETE) y cambiarStatus (PATCH); completar(...) DELEGA en
 *     cambiarStatus.
 *   - cambiarStatus TRADUCE la checked TaskValidationException que lanza setStatus a la unchecked
 *     TaskStateException -> el advice la mapea a 422. Sin tocar el dominio.
 *
 * La existencia del proyecto al crear (404) se valida en el controller (contra ProjectService): este
 * service no depende del repositorio de proyectos, y así el filtrado por proyecto vive solo en
 * ProjectService.tareasDe.
 */
@Service
public class TaskService {

    private final TaskRepository repository;

    public TaskService(TaskRepository repository) {
        this.repository = repository;
    }

    /**
     * Crea una tarea a partir del DTO de entrada y el projectId del PATH. El TaskMapper pasa por la
     * factory Task.crear (status=TODO, id=null, regla "dueDate no en el pasado"); el repositorio le
     * asigna el id en save. La checked sube al advice si el título o la fecha no cumplen (-> 400).
     */
    public Task crear(TaskRequest request, Long projectId) throws TaskValidationException {
        Task nueva = TaskMapper.aEntidadNueva(request, projectId);
        return repository.save(nueva);
    }

    /**
     * Reemplazo COMPLETO (PUT): busca la tarea (404 si no existe), y arma una tarea rehidratada con el
     * MISMO id, conservando status y projectId actuales; el resto viene del request. save hace upsert.
     */
    public Task reemplazar(Long id, TaskRequest request) throws TaskValidationException {
        Task actual = repository.findById(id)
                .orElseThrow(() -> new TaskNotFoundException(id));
        Task reemplazo = TaskMapper.aReemplazo(id, actual.getStatus(), actual.getProjectId(), request);
        return repository.save(reemplazo);
    }

    /**
     * Elimina una tarea (DELETE): existe -> borra (204 en el controller); no existe -> TaskNotFound
     * -> el advice responde 404. El findById previo hace explícito el "no existe" (vía Optional).
     */
    public void eliminar(Long id) {
        repository.findById(id)
                .orElseThrow(() -> new TaskNotFoundException(id));
        repository.deleteById(id);
    }

    /**
     * Cambia el estado (PATCH): busca la tarea (404 si no existe) y aplica setStatus, que puede lanzar
     * la CHECKED TaskValidationException por la regla "no DONE sin assignee". La CAPTURA y la TRADUCE
     * a la unchecked TaskStateException -> el advice la mapea a 422. El dominio (setStatus) no se toca.
     */
    public Task cambiarStatus(Long id, TaskStatus nuevoStatus) {
        Task task = repository.findById(id)
                .orElseThrow(() -> new TaskNotFoundException(id));
        try {
            task.setStatus(nuevoStatus);
        } catch (TaskValidationException e) {
            throw new TaskStateException(e.getMessage());
        }
        return repository.save(task);
    }

    /**
     * Cambia el responsable de una tarea ya encontrada. Una tarea DONE conserva a quien la terminó.
     */
    public Task reasignar(Task tarea, Long assigneeId) {
        if (tarea.getStatus() == TaskStatus.DONE) {
            throw new TaskStateException("No se puede reasignar una tarea terminada.");
        }
        tarea.setAssigneeId(assigneeId);
        return repository.save(tarea);
    }

    /**
     * Completa una tarea (la pasa a DONE). DELEGA en cambiarStatus(id, DONE): un
     * solo camino para "cambiar de estado", que además hereda la traducción a 422.
     */
    public Task completar(Long id) {
        return cambiarStatus(id, TaskStatus.DONE);
    }

    /**
     * Lista todas las tareas ordenadas con la estrategia POR_URGENCIA (reuso LITERAL de la Strategy de
     * TaskOrders): vencidas primero, luego prioridad HIGH->LOW, luego fecha ascendente (nulls al final).
     */
    public List<Task> listar() {
        return repository.findAll().stream()
                .sorted(TaskOrders.POR_URGENCIA)
                .toList();
    }

    /** Filtra las tareas por estado (?status=). '==' entre enums es seguro. */
    public List<Task> porEstado(TaskStatus status) {
        return repository.findAll().stream()
                .filter(t -> t.getStatus() == status)
                .toList();
    }

    /**
     * Tareas vencidas de todos los proyectos (GET /tasks/overdue). La regla es la del
     * dominio, Task.estaVencida(); el orden, TaskOrders.POR_FECHA: la más vencida primero.
     */
    public List<Task> vencidas() {
        return repository.findAll().stream()
                .filter(Task::estaVencida)
                .sorted(TaskOrders.POR_FECHA)
                .toList();
    }

    /**
     * Tareas sin responsable de todos los proyectos, en cualquier estado (GET /tasks/unassigned).
     * La regla es ReportService.SIN_ASIGNAR; el orden, TaskOrders.POR_FECHA: por fecha ascendente y las
     * que no tienen fecha al final.
     */
    public List<Task> sinResponsable() {
        return repository.findAll().stream()
                .filter(ReportService.SIN_ASIGNAR)
                .sorted(TaskOrders.POR_FECHA)
                .toList();
    }

    /** Busca una tarea por id: delega en el repositorio y deja subir el Optional TAL CUAL. */
    public Optional<Task> buscarPorId(Long id) {
        return repository.findById(id);
    }

    /** Filtro por prioridad (?priority=): MISMO patrón que porEstado. */
    public List<Task> porPrioridad(Priority priority) {
        return repository.findAll().stream()
                .filter(t -> t.getPriority() == priority)
                .toList();
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>10s</sub>

### `view`

**view the file at C:\\Users\\josu\\taskflow-copilot-josu989\\src\\test\\java\\com\\taskflow\\slice\\ReasignarTareaControllerTest.java.**

`C:\Users\josu\taskflow-copilot-josu989\src\test\java\com\taskflow\slice\ReasignarTareaControllerTest.java (lines 1-end)`

<details>
<summary>101 lines</summary>

```
package com.taskflow.slice;

import com.taskflow.controller.TaskController;
import com.taskflow.dto.TaskResponse;
import com.taskflow.exception.TaskNotFoundException;
import com.taskflow.exception.TaskStateException;
import com.taskflow.exception.TaskValidationException;
import com.taskflow.model.Priority;
import com.taskflow.model.Task;
import com.taskflow.model.TaskStatus;
import com.taskflow.security.JwtAuthenticationFilter;
import com.taskflow.service.ProjectService;
import com.taskflow.service.TaskService;
import org.junit.jupiter.api.Test;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.boot.test.autoconfigure.web.servlet.AutoConfigureMockMvc;
import org.springframework.boot.test.autoconfigure.web.servlet.WebMvcTest;
import org.springframework.http.MediaType;
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;

import java.util.Optional;

import static org.mockito.ArgumentMatchers.any;
import static org.mockito.ArgumentMatchers.eq;
import static org.mockito.Mockito.doThrow;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.patch;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

/** Slice web de PATCH /tasks/{id}/assignee: contrato HTTP y validación del request. */
@WebMvcTest(TaskController.class)
@AutoConfigureMockMvc(addFilters = false)
class ReasignarTareaControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private TaskService taskService;

    @MockitoBean
    private ProjectService projectService;

    @MockitoBean
    private JwtAuthenticationFilter jwtAuthenticationFilter;

    @Test
    void patchAssignee_existente_devuelve200ConLaTareaActualizada() throws Exception {
        Task tarea = tarea(4L, TaskStatus.TODO, null);
        Task actualizada = tarea(4L, TaskStatus.TODO, 2L);
        when(taskService.buscarPorId(4L)).thenReturn(Optional.of(tarea));
        when(taskService.reasignar(tarea, 2L)).thenReturn(actualizada);

        mockMvc.perform(patch("/tasks/4/assignee")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("{\"assigneeId\":2}"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$.id").value(4))
                .andExpect(jsonPath("$.title").value("Tarea 4"))
                .andExpect(jsonPath("$.description").value("desc"))
                .andExpect(jsonPath("$.status").value("TODO"))
                .andExpect(jsonPath("$.priority").value("MED"))
                .andExpect(jsonPath("$.projectId").value(1))
                .andExpect(jsonPath("$.assigneeId").value(2))
                .andExpect(jsonPath("$.dueDate").doesNotExist());
    }

    @Test
    void patchAssignee_done_devuelve422() throws Exception {
        Task tarea = tarea(2L, TaskStatus.DONE, 1L);
        when(taskService.buscarPorId(2L)).thenReturn(Optional.of(tarea));
        doThrow(new TaskStateException("No se puede reasignar una tarea terminada."))
                .when(taskService).reasignar(tarea, 3L);

        mockMvc.perform(patch("/tasks/2/assignee")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("{\"assigneeId\":3}"))
                .andExpect(status().isUnprocessableEntity())
                .andExpect(jsonPath("$.status").value(422))
                .andExpect(jsonPath("$.message").value("No se puede reasignar una tarea terminada."));
    }

    @Test
    void patchAssignee_tareaInexistente_devuelve404() throws Exception {
        when(taskService.buscarPorId(99L)).thenReturn(Optional.empty());

        mockMvc.perform(patch("/tasks/99/assignee")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("{\"assigneeId\":2}"))
                .andExpect(status().isNotFound())
                .andExpect(jsonPath("$.status").value(404));
    }

    @Test
    void patchAssignee_cuerpoVacio_devuelve400YNoReasigna() throws Exception {
        mockMvc.perform(patch("/tasks/6/assignee")
                        .contentType(MediaType.APPLICATION_JSON)
                        .content("{}"))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.status").value(400))
                .andExpect(jsonPath("$.errors[0]").value("assigneeId: El responsable es obligatorio."));

        verify(taskService, never()).reasignar(any(Task.class), eq(2L));
    }

    private Task tarea(Long id, TaskStatus status, Long assigneeId) {
        try {
            return new Task(id, "Tarea " + id, "desc", status, Priority.MED, 1L, assigneeId, null);
        } catch (TaskValidationException e) {
            throw new IllegalStateException("dato de prueba inválido", e);
        }
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>10s</sub>

### `view`

**view the file at C:\\Users\\josu\\taskflow-copilot-josu989\\src\\test\\java\\com\\taskflow\\unit\\ReasignarTareaServiceTest.java.**

`C:\Users\josu\taskflow-copilot-josu989\src\test\java\com\taskflow\unit\ReasignarTareaServiceTest.java (lines 1-end)`

<details>
<summary>49 lines</summary>

```
package com.taskflow.unit;

import com.taskflow.exception.TaskStateException;
import com.taskflow.exception.TaskValidationException;
import com.taskflow.model.Priority;
import com.taskflow.model.Task;
import com.taskflow.model.TaskStatus;
import com.taskflow.repository.TaskRepository;
import com.taskflow.service.TaskService;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.ArgumentCaptor;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.ArgumentMatchers.any;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

/** Unit de TaskService.reasignar: prueba la mutación y la regla de tareas terminadas. */
@ExtendWith(MockitoExtension.class)
class ReasignarTareaServiceTest {

    @Mock
    private TaskRepository repository;

    @InjectMocks
    private TaskService service;

    @Test
    void reasignar_todoSinResponsable_guardaElResponsablePedido() throws TaskValidationException {
        Task tarea = tarea(1L, TaskStatus.TODO, null);
        when(repository.save(any(Task.class))).thenAnswer(invocation -> invocation.getArgument(0));

        service.reasignar(tarea, 2L);

        ArgumentCaptor<Task> captor = ArgumentCaptor.forClass(Task.class);
        verify(repository).save(captor.capture());
        assertEquals(2L, captor.getValue().getAssigneeId());
    }

    @Test
    void reasignar_done_lanzaTaskStateExceptionYNoGuarda() throws TaskValidationException {
        Task tarea = tarea(2L, TaskStatus.DONE, 1L);

        TaskStateException exception = assertThrows(TaskStateException.class,
                () -> service.reasignar(tarea, 2L));

        assertEquals("No se puede reasignar una tarea terminada.", exception.getMessage());
        verify(repository, never()).save(any(Task.class));
    }

    private Task tarea(Long id, TaskStatus status, Long assigneeId) throws TaskValidationException {
        return new Task(id, "Tarea " + id, "desc", status, Priority.MED, 1L, assigneeId, null);
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>18s</sub>

### `view`

**view the file at C:\\Users\\josu\\taskflow-copilot-josu989\\src\\main\\java\\com\\taskflow\\model\\Task.java.**

`C:\Users\josu\taskflow-copilot-josu989\src\main\java\com\taskflow\model\Task.java (lines 1-end)`

<details>
<summary>226 lines</summary>

```
package com.taskflow.model;

import com.taskflow.exception.TaskValidationException;
import jakarta.persistence.Column;
import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;
import jakarta.persistence.Table;

import java.time.LocalDate;
import java.util.Objects;

/**
 * Task — entidad central del dominio TaskFlow (persistida con JPA).
 *
 * Es una clase de dominio normal (8 campos, validaciones, comportamiento): NO hay un "modelo de
 * BD" aparte. Lo que la hace entidad, todo por anotación:
 *   - @Entity + @Table(name = "tasks"): esta clase mapea a la tabla TASKS.
 *   - @Id + @GeneratedValue(IDENTITY): el id lo asigna la BD (columna autoincremental). Nada de
 *     secuencia manual en Java: el id lo pone la BD y nadie más.
 *   - @Enumerated(STRING) en status y priority: se guardan como TEXTO ('TODO'), NUNCA como ORDINAL
 *     (0,1,2): reordenar o insertar un enum corrompería datos históricos. El orden LOW,MED,HIGH
 *     es contrato del SORT (compareTo), no del almacenamiento.
 *   - relación @ManyToOne Task->Project (patrón "asociación de solo lectura"): la COLUMNA la
 *     manda el escalar 'projectId' (por eso Task.crear, TaskService, mappers y DTOs hablan de projectId);
 *     el objeto 'project' solo NAVEGA. Frase ancla: "la columna manda; el objeto navega".
 *
 * Tensión JPA vs validaciones: JPA rehidrata
 * por reflexión con un constructor sin args protegido, SIN pasar por las validaciones. Está bien:
 * Task.crear(...) sigue siendo el ÚNICO camino de CREACIÓN de negocio; JPA solo REHIDRATA datos que
 * ya existían (la distinción crear/rehidratar).
 *
 * OJO: las columnas persistentes NO pueden ser 'final' (JPA las escribe por reflexión tras el no-arg);
 * por eso title/description/projectId/dueDate no son 'final'. La inmutabilidad
 * de negocio la sigue garantizando la ausencia de setters públicos para esos campos.
 */
@Entity
@Table(name = "tasks")
public class Task implements Comparable<Task> {

    // Reglas de longitud del título (regla de negocio).
    private static final int TITULO_MIN = 3;
    private static final int TITULO_MAX = 120;

    // id nace null; lo asigna la BD (IDENTITY). Ver setId (uso interno de JPA/repo).
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 120)
    private String title;

    private String description;                 // por convención -> columna DESCRIPTION

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private TaskStatus status;                  // texto 'TODO'/'IN_PROGRESS'/'DONE' (nunca 0/1/2)

    @Enumerated(EnumType.STRING)
    @Column(nullable = false)
    private Priority priority;                  // texto 'LOW'/'MED'/'HIGH'

    // La COLUMNA project_id la posee este escalar (insertable/updatable por default). Sigue siendo
    // el dueño: Task.crear, el mapper y el servicio hablan con projectId, no con el objeto.
    @Column(name = "project_id", nullable = false)
    private Long projectId;

    // assigneeId se queda Long a secas (juicio explícito): es nullable, NUNCA navegamos al User
    // completo al leer tareas, y las derived queries operan igual. No toda FK necesita ser objeto:
    // mapea objeto cuando NAVEGAS, deja el id cuando solo REFERENCIAS.
    @Column(name = "assignee_id")
    private Long assigneeId;

    private LocalDate dueDate;                  // por convención -> columna DUE_DATE (camelCase->snake_case)

    /**
     * Asociación de SOLO LECTURA hacia el proyecto. Comparte la MISMA columna project_id con
     * el escalar de arriba, pero marcada insertable=false/updatable=false: no escribe la columna (el
     * escalar lo hace), solo permite NAVEGAR (task.getProject().getName()). LAZY: no se carga hasta
     * que se toca — y fuera de una sesión abierta, tocarla lanza LazyInitializationException (por eso
     * la API responde con DTOs, nunca con la entidad).
     */
    @ManyToOne(fetch = FetchType.LAZY)
    @JoinColumn(name = "project_id", insertable = false, updatable = false)
    private Project project;

    /**
     * Constructor NO-ARG protegido: EXCLUSIVO de JPA (rehidratación por reflexión). Nunca es un camino
     * de creación de negocio. Su existencia es obligatoria para cualquier @Entity: sin él, al arrancar
     * Hibernate lanza "No default constructor for entity: com.taskflow.model.Task".
     */
    protected Task() {
        // solo para JPA: rehidratación, nunca creación de negocio
    }

    /**
     * Constructor de REHIDRATACIÓN: reconstruye una tarea que YA existía (semilla del DataSeeder,
     * datos releídos). Valida las INVARIANTES que siempre deben cumplirse (título y proyecto), pero
     * NO la regla temporal de dueDate: una tarea vencida es un dato válido que hay que poder releer.
     */
    public Task(Long id, String title, String description, TaskStatus status,
                Priority priority, Long projectId, Long assigneeId, LocalDate dueDate)
            throws TaskValidationException {
        // Invariante 1: título obligatorio, 3-120 chars.
        if (title == null || title.isBlank()) {
            throw new TaskValidationException("El título es obligatorio (no puede ir vacío).");
        }
        if (title.length() < TITULO_MIN || title.length() > TITULO_MAX) {
            throw new TaskValidationException(
                    "El título debe tener entre " + TITULO_MIN + " y " + TITULO_MAX
                            + " caracteres; recibí " + title.length() + ": \"" + title + "\".");
        }
        // Invariante 2: una tarea no puede existir sin proyecto (regla de negocio).
        if (projectId == null) {
            throw new TaskValidationException(
                    "Una tarea no puede existir sin proyecto (projectId == null).");
        }
        this.id = id;
        this.title = title;
        this.description = description;
        this.status = status;
        this.priority = priority;
        this.projectId = projectId;
        this.assigneeId = assigneeId;
        this.dueDate = dueDate;
    }

    /**
     * Factory de CREACIÓN de negocio: añade la regla temporal (dueDate no en el pasado) y delega en
     * el constructor. id nace null, status nace TODO. La usan el mapper y el servicio tal cual: que
     * Task sea @Entity no cambia esta firma.
     */
    public static Task crear(String title, String description, Priority priority,
                             LocalDate dueDate, Long projectId, Long assigneeId)
            throws TaskValidationException {
        if (dueDate != null && dueDate.isBefore(LocalDate.now())) {
            throw new TaskValidationException(
                    "La fecha límite no puede estar en el pasado: " + dueDate + ".");
        }
        return new Task(null, title, description, TaskStatus.TODO, priority, projectId, assigneeId, dueDate);
    }

    // ---- Comportamiento: vive CON los datos ----

    /** true si tiene fecha, ya pasó, y la tarea aún no está terminada. */
    public boolean estaVencida() {
        return dueDate != null && dueDate.isBefore(LocalDate.now()) && status != TaskStatus.DONE;
    }

    // ---- Getters ----

    public Long getId() {
        return id;
    }

    /** Uso interno (JPA/repo) para el id autoincremental. Nadie más lo llama a mano. */
    public void setId(Long id) {
        this.id = id;
    }

    public String getTitle() {
        return title;
    }

    public String getDescription() {
        return description;
    }

    public TaskStatus getStatus() {
        return status;
    }

    public Priority getPriority() {
        return priority;
    }

    public Long getProjectId() {
        return projectId;
    }

    public Long getAssigneeId() {
        return assigneeId;
    }

    public LocalDate getDueDate() {
        return dueDate;
    }

    /**
     * Navega al proyecto asociado (asociación de solo lectura). Fuera de una sesión JPA abierta puede
     * lanzar LazyInitializationException (por eso la API expone DTOs, no la entidad). En el runtime
     * nadie del camino principal lo usa; existe para NAVEGAR cuando haga falta.
     */
    public Project getProject() {
        return project;
    }

    // ---- Setters SOLO donde el dominio muta ----

    /**
     * Cambia el estado aplicando la regla de negocio: no se puede pasar a DONE una tarea sin
     * responsable (assigneeId). La regla vive AQUÍ, no en el servicio ni en el controller.
     */
    public void setStatus(TaskStatus status) throws TaskValidationException {
        if (status == TaskStatus.DONE && assigneeId == null) {
            throw new TaskValidationException(
                    "No se puede marcar como " + TaskStatus.DONE
                            + " una tarea sin responsable: \"" + title + "\".");
        }
        this.status = status;
    }

    public void setPriority(Priority priority) {
        this.priority = priority;
    }

    public void setAssigneeId(Long assigneeId) {
        this.assigneeId = assigneeId;
    }

    // ---- Identidad de ENTIDAD por id (literalmente lo que hace JPA) ----

    @Override
    public boolean equals(Object o) {
        if (this == o) {
            return true;
        }
        if (o == null || getClass() != o.getClass()) {
            return false;
        }
        Task otra = (Task) o;
        return Objects.equals(id, otra.id);
    }

    @Override
    public int hashCode() {
        return Objects.hash(id);
    }

    // ---- Orden natural por prioridad (Comparable) ----

    @Override
    public int compareTo(Task otra) {
        return this.priority.compareTo(otra.priority);
    }

    @Override
    public String toString() {
        return "Task{id=" + id
                + ", title='" + title + '\''
                + ", status=" + status
                + ", priority=" + priority
                + ", assigneeId=" + (assigneeId == null ? "sin asignar" : assigneeId)
                + ", dueDate=" + (dueDate == null ? "sin fecha" : dueDate)
                + (estaVencida() ? " *VENCIDA*" : "")
                + '}';
    }
}


[cost: 2% used · $0.29 left]
```

</details>


---

<sub>18s</sub>

### `view` — Failed

**view the file at C:\\Users\\josu\\taskflow-copilot-josu989\\src\\main\\java\\com\\taskflow\\exception\\GlobalExceptionHandler.java.**

`C:\Users\josu\taskflow-copilot-josu989\src\main\java\com\taskflow\exception\GlobalExceptionHandler.java (lines 1-end)`

```
Path does not exist
```


---

<sub>18s</sub>

### `view`

**view the file at C:\\Users\\josu\\taskflow-copilot-josu989\\src\\main\\java\\com\\taskflow\\dto\\TaskStatusUpdateRequest.java.**

`C:\Users\josu\taskflow-copilot-josu989\src\main\java\com\taskflow\dto\TaskStatusUpdateRequest.java (lines 1-end)`

<details>
<summary>18 lines</summary>

```
package com.taskflow.dto;

import com.taskflow.model.TaskStatus;
import jakarta.validation.constraints.NotNull;

/**
 * TaskStatusUpdateRequest — el cuerpo del PATCH /tasks/{id}/status. Un DTO por OPERACIÓN: el
 * único campo que este endpoint puede tocar es el estado. Es la respuesta al riesgo del PUT: en vez
 * de reemplazar TODA la tarea para cambiar un campo, un DTO chico y preciso.
 *
 * @NotNull sobre el enum: si el JSON trae {"status": null} o no trae la clave, la validación da 400.
 * OJO al orden parseo -> validación: {"status":"FINISHED"} (valor que no matchea el enum) NUNCA llega
 * a @NotNull; truena antes, en la deserialización de Jackson (HttpMessageNotReadableException -> 400).
 */
public record TaskStatusUpdateRequest(

        @NotNull(message = "El estado es obligatorio.")
        TaskStatus status
) {
}


[cost: 2% used · $0.29 left]
```

</details>


---

<sub>18s</sub>

### `rg`

**ReasignarTarea|TaskAssigneeUpdateRequest|patchAssignee|reasignar**

`"ReasignarTarea|TaskAssigneeUpdateRequest|patchAssignee|reasignar"`

<details>
<summary>72 matches</summary>

```diff
[grep content: 94 matches across 8 file(s) under C:/Users/josu/taskflow-copilot-josu989; compact summary]
specs/assignee.md (10 match(es)):
  23: `No se puede reasignar una tarea terminada.`. Se lanza `TaskStateException`, la misma que usa
  41: `public record TaskAssigneeUpdateRequest(@NotNull @Positive Long assigneeId)`, con su Javadoc, en la
  44: - Método nuevo en `TaskService`: `public Task reasignar(Task tarea, Long assigneeId)`. Recibe la
  48: `@PathVariable("id") Long id` y `@Valid @RequestBody TaskAssigneeUpdateRequest request`.
  54: - **Unit** `src/test/java/com/taskflow/unit/ReasignarTareaServiceTest.java`, con
  59: - **Slice** `src/test/java/com/taskflow/slice/ReasignarTareaControllerTest.java`, con
  63: - `422` cuando `reasignar` lanza `TaskStateException`;
  65: - `400` con el cuerpo `{}`, y `reasignar` **nunca** se llama (`verify(taskService, never())`).
  77: | 4 | `PATCH /tasks/2/assignee` con `{"assigneeId": 3}` | `422` con `message` = `No se puede reasignar una tarea terminada.` (la 2 es `DONE`) |
  86: - No toques archivos fuera de `TaskAssigneeUpdateRequest.java` (nuevo), `TaskService.java`,
semana3/proyecto-final.diff (31 match(es)):
  9: +import com.taskflow.dto.TaskAssigneeUpdateRequest;
  29: + Task actualizada = taskService.reasignar(tarea, request.assigneeId());
  37: +++ b/src/main/java/com/taskflow/dto/TaskAssigneeUpdateRequest.java
  66: + public Task reasignar(Task tarea, Long assigneeId) {
  81: +++ b/src/test/java/com/taskflow/slice/ReasignarTareaControllerTest.java
  138: + when(taskService.reasignar(tarea, 2L)).thenReturn(actualizada);
  158: + doThrow(new TaskStateException("No se puede reasignar una tarea terminada."))
  170: + void patchAssignee_tareaInexistente_devuelve404() throws Exception {
  200: diff --git a/src/test/java/com/taskflow/unit/ReasignarTareaServiceTest.java b/src/test/java/com/taskflow/unit/ReasignarTareaServiceTest.java
  231: +class ReasignarTareaServiceTest {
  244: + service.reasignar(tarea, 2L);
  258: + assertEquals("No se puede reasignar una tarea terminada.", exception.getMessage());
  ... 19 more match(es) omitted in this file
semana3/sesion-implementacion.md (28 match(es)):
  87: `No se puede reasignar una tarea terminada.`. Se lanza `TaskStateException`, la misma que usa
  108: - Método nuevo en `TaskService`: `public Task reasignar(Task tarea, Long assigneeId)`. Recibe la
  123: - **Slice** `src/test/java/com/taskflow/slice/ReasignarTareaControllerTest.java`, con
  129: - `400` con el cuerpo `{}`, y `reasignar` **nunca** se llama (`verify(taskService, never())`).
  2054: La especificación confirma que no hace falta mapper nuevo ni dependencias  ... [+96 chars] ...  nuevas. También respetaré la regla de 422 para tareas `DONE` antes de guardar.
  2278: `"reasignar|TaskAssigneeUpdateRequest" in *.java (src)`
  2391: **patchAssignee|reasignar|TaskAssigneeUpdateRequest**
  2399: C:\Users\josu\taskflow-copilot-josu989\src\main\java\com\taskflow\controller\TaskController.java:import com.taskflow.dto.TaskAssigneeUpdateRequest;
  2402: C:\Users\josu\taskflow-copilot-josu989\src\main\java\com\taskflow\controller\TaskController.java: Task actualizada = taskService.reasignar(tarea, request.assigneeId());
  2418: `"patchAssignee|reasignar|TaskAssigneeUpdateRequest" (src\main\java\com\taskflow\controller\TaskController.java)`
  2426: C:\Users\josu\taskflow-copilot-josu989\src\main\java\com\taskflow\controller\TaskController.java:164: @Valid @RequestBody TaskAssigneeUpdateRequest request) {
  2441: **Implementado.** Se creó `TaskAssigneeUpdateRequest.java` y los tests `Re ... [+27 chars] ... ontrollerTest.java`; se modificaron `TaskService.java` y `TaskController.java`.
  ... 16 more match(es) omitted in this file
src/test/java/com/taskflow/unit/ReasignarTareaServiceTest.java (7 match(es)):
  24: /** Unit de TaskService.reasignar: prueba la mutación y la regla de tareas terminadas. */
  26: class ReasignarTareaServiceTest {
  35: void reasignar_todoSinResponsable_guardaElResponsablePedido() throws TaskValidationException {
  39: service.reasignar(tarea, 2L);
  47: void reasignar_done_lanzaTaskStateExceptionYNoGuarda() throws TaskValidationException {
  51: () -> service.reasignar(tarea, 2L));
  53: assertEquals("No se puede reasignar una tarea terminada.", exception.getMessage());
src/main/java/com/taskflow/service/TaskService.java (2 match(es)):
  92: public Task reasignar(Task tarea, Long assigneeId) {
  94: throw new TaskStateException("No se puede reasignar una tarea terminada.");
src/main/java/com/taskflow/dto/TaskAssigneeUpdateRequest.java (2 match(es)):
  7: * TaskAssigneeUpdateRequest — el cuerpo del PATCH /tasks/{id}/assignee. El único campo que este
  10: public record TaskAssigneeUpdateRequest(
src/test/java/com/taskflow/slice/ReasignarTareaControllerTest.java (10 match(es)):
  37: class ReasignarTareaControllerTest {
  52: void patchAssignee_existente_devuelve200ConLaTareaActualizada() throws Exception {
  56: when(taskService.reasignar(tarea, 2L)).thenReturn(actualizada);
  73: void patchAssignee_done_devuelve422() throws Exception {
  76: doThrow(new TaskStateException("No se puede reasignar una tarea terminada."))
  77: .when(taskService).reasignar(tarea, 3L);
  84: .andExpect(jsonPath("$.message").value("No se puede reasignar una tarea terminada."));
  88: void patchAssignee_tareaInexistente_devuelve404() throws Exception {
  99: void patchAssignee_cuerpoVacio_devuelve400YNoReasigna() throws Exception {
  107: verify(taskService, never()).reasignar(any(Task.class), eq(2L));
src/main/java/com/taskflow/controller/TaskController.java (4 match(es)):
  5: import com.taskflow.dto.TaskAssigneeUpdateRequest;
  163: public TaskResponse patchAssignee(@PathVariable("id") Long id,
  164: @Valid @RequestBody TaskAssigneeUpdateRequest request) {
  167: Task actualizada = taskService.reasignar(tarea, request.assigneeId());
[extensions: .java=5, .md=2, .diff=1]

[cost: 2% used · $0.29 left]
```

</details>


---

<sub>20s</sub>

### `glob`

**src/main/java/com/taskflow/exception/\*.java**

`"src/main/java/com/taskflow/exception/*.java"`

<details>
<summary>6 matches</summary>

```
C:\Users\josu\taskflow-copilot-josu989\src\main\java\com\taskflow\exception\UsernameAlreadyExistsException.java
C:\Users\josu\taskflow-copilot-josu989\src\main\java\com\taskflow\exception\TaskValidationException.java
C:\Users\josu\taskflow-copilot-josu989\src\main\java\com\taskflow\exception\TaskStateException.java
C:\Users\josu\taskflow-copilot-josu989\src\main\java\com\taskflow\exception\TaskNotFoundException.java
C:\Users\josu\taskflow-copilot-josu989\src\main\java\com\taskflow\exception\ProjectNotFoundException.java

[cost: 3% used · $0.29 left]
```

</details>


---

<sub>28s</sub>

### Copilot

| # | Gravedad | Archivo:línea | Punto de la checklist | Qué pasa | Qué harías |
|---|---|---|---|---|---|
| 1 | **Corregir** | `src/test/java/com/taskflow/slice/ReasignarTareaControllerTest.java:107` | Tests que prueban algo | `verify(... never()).reasignar(any(Task.class), eq(2L))` solo verifica que no se use el argumento `2L`; una llamada incorrecta con otro ID pasaría el test. | Verificar cualquier llamada: `verify(taskService, never()).reasignar(any(Task.class), anyLong())`. |

El alcance coincide con la especificación, no se modifican tests existentes, y la implementación reutiliza `Task.setAssigneeId`, `TaskStateException`, el DTO validado y el `TaskResponse` existente.

### Casos sin test

- `assigneeId: null` explícito.
- `assigneeId: 0` o menor que cero.
- Comprobación de persistencia mediante `GET /tasks/4` después del PATCH.
- Seguridad: PATCH sin token devuelve `401`.

**Veredicto: CAMBIOS PEDIDOS**

---

<sub>Generated by [GitHub Copilot CLI](https://github.com/features/copilot/cli)</sub>
