# Copilot CLI Session

> [!NOTE]
> - **Session ID:** `75d4b69f-c300-4a82-9bbc-70028da17f83`  
> - **Started:** 9/12/2026, 1:59:52 p.m.  
> - **Duration:** 29s  
> - **Exported:** 9/12/2026, 2:00:21 p.m.  

---

<sub>3s</sub>

### User

Revisa semana3/proyecto-final.diff contra la especificación specs/search.md.

---

<sub>4s</sub>

### `skill`

**crear-endpoint-taskflow**

<details>
<summary>Arguments</summary>

```json
{
  "skill": "crear-endpoint-taskflow"
}
```

</details>

```
Skill "crear-endpoint-taskflow" loaded successfully. Follow the instructions in the skill context.

[cost: 0% used · $0.30 left]
```


---

<sub>6s</sub>

### `view`

**view the file at C:\\Users\\duend\\taskflow-copilot-javrstudent-sys\\semana3\\proyecto-final.diff.**

`C:\Users\duend\taskflow-copilot-javrstudent-sys\semana3\proyecto-final.diff`

<details>
<summary>195 lines</summary>

```diff
diff --git a/src/main/java/com/taskflow/controller/TaskController.java b/src/main/java/com/taskflow/controller/TaskController.java
index 99ec81a..86a677e 100644
--- a/src/main/java/com/taskflow/controller/TaskController.java
+++ b/src/main/java/com/taskflow/controller/TaskController.java
@@ -86,6 +86,15 @@ public class TaskController {
         return taskService.sinResponsable().stream().map(TaskMapper::aResponse).toList();
     }
 
+    /** GET /tasks/search?q= — busca tareas por título. */
+    @Operation(summary = "Busca tareas por título",
+            description = "Busca tareas en todos los proyectos por un fragmento del título, sin distinguir mayúsculas.")
+    @GetMapping("/tasks/search")
+    public List<TaskResponse> buscarPorTitulo(
+            @RequestParam(name = "q", required = false) String q) throws TaskValidationException {
+        return taskService.buscarPorTitulo(q).stream().map(TaskMapper::aResponse).toList();
+    }
+
     /** GET /tasks/{id} — 200 con TaskResponse, o 404 uniforme (orElseThrow -> advice). */
     @Operation(summary = "Obtiene una tarea por id",
             description = "200 con el TaskResponse; 404 uniforme si el id no existe.")
diff --git a/src/main/java/com/taskflow/service/TaskService.java b/src/main/java/com/taskflow/service/TaskService.java
index 5963cd4..02c4565 100644
--- a/src/main/java/com/taskflow/service/TaskService.java
+++ b/src/main/java/com/taskflow/service/TaskService.java
@@ -138,4 +138,15 @@ public class TaskService {
                 .filter(t -> t.getPriority() == priority)
                 .toList();
     }
+
+    /** Busca tareas por título, recortando la consulta y ordenando alfabéticamente. */
+    public List<Task> buscarPorTitulo(String q) throws TaskValidationException {
+        String consulta = q == null ? "" : q.strip();
+        if (consulta.isEmpty()) {
+            throw new TaskValidationException("El parámetro 'q' es obligatorio.");
+        }
+        return repository.findByTitleContainingIgnoreCase(consulta).stream()
+                .sorted(TaskOrders.POR_TITULO)
+                .toList();
+    }
 }
diff --git a/src/test/java/com/taskflow/slice/BusquedaTareasControllerTest.java b/src/test/java/com/taskflow/slice/BusquedaTareasControllerTest.java
new file mode 100644
index 0000000..7b5e97b
--- /dev/null
+++ b/src/test/java/com/taskflow/slice/BusquedaTareasControllerTest.java
@@ -0,0 +1,72 @@
+package com.taskflow.slice;
+
+import com.taskflow.controller.TaskController;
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
+import org.springframework.test.context.bean.override.mockito.MockitoBean;
+import org.springframework.test.web.servlet.MockMvc;
+
+import java.util.List;
+
+import static org.mockito.Mockito.when;
+import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
+import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
+import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;
+
+@WebMvcTest(TaskController.class)
+@AutoConfigureMockMvc(addFilters = false)
+class BusquedaTareasControllerTest {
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
+    void buscarPorTitulo_conResultados_devuelveIdsYTitulosEnOrden() throws Exception {
+        when(taskService.buscarPorTitulo("api")).thenReturn(List.of(
+                tarea(9L, "Documentar la API con Swagger"),
+                tarea(5L, "Optimizar consultas de la API")));
+
+        mockMvc.perform(get("/tasks/search").param("q", "api"))
+                .andExpect(status().isOk())
+                .andExpect(jsonPath("$[0].id").value(9))
+                .andExpect(jsonPath("$[0].title").value("Documentar la API con Swagger"))
+                .andExpect(jsonPath("$[1].id").value(5))
+                .andExpect(jsonPath("$[1].title").value("Optimizar consultas de la API"));
+    }
+
+    @Test
+    void buscarPorTitulo_sinParametro_devuelve400ConMensajeUniforme() throws Exception {
+        when(taskService.buscarPorTitulo(null))
+                .thenThrow(new TaskValidationException("El parámetro 'q' es obligatorio."));
+
+        mockMvc.perform(get("/tasks/search"))
+                .andExpect(status().isBadRequest())
+                .andExpect(jsonPath("$.message").value("El parámetro 'q' es obligatorio."));
+    }
+
+    private Task tarea(Long id, String titulo) {
+        try {
+            return new Task(id, titulo, "desc", TaskStatus.TODO, Priority.MED, 1L, 1L, null);
+        } catch (TaskValidationException e) {
+            throw new IllegalStateException("dato de prueba inválido", e);
+        }
+    }
+}
diff --git a/src/test/java/com/taskflow/unit/BusquedaTareasServiceTest.java b/src/test/java/com/taskflow/unit/BusquedaTareasServiceTest.java
new file mode 100644
index 0000000..5fef0a4
--- /dev/null
+++ b/src/test/java/com/taskflow/unit/BusquedaTareasServiceTest.java
@@ -0,0 +1,71 @@
+package com.taskflow.unit;
+
+import com.taskflow.exception.TaskValidationException;
+import com.taskflow.model.Priority;
+import com.taskflow.model.Task;
+import com.taskflow.model.TaskStatus;
+import com.taskflow.repository.TaskRepository;
+import com.taskflow.service.TaskService;
+import org.junit.jupiter.api.Test;
+import org.junit.jupiter.api.extension.ExtendWith;
+import org.mockito.InjectMocks;
+import org.mockito.Mock;
+import org.mockito.junit.jupiter.MockitoExtension;
+
+import java.util.List;
+
+import static org.junit.jupiter.api.Assertions.assertEquals;
+import static org.junit.jupiter.api.Assertions.assertThrows;
+import static org.mockito.Mockito.never;
+import static org.mockito.Mockito.verify;
+import static org.mockito.Mockito.when;
+
+@ExtendWith(MockitoExtension.class)
+class BusquedaTareasServiceTest {
+
+    @Mock
+    private TaskRepository repository;
+
+    @InjectMocks
+    private TaskService service;
+
+    @Test
+    void buscarPorTitulo_ordenAlfabeticoPorTitulo() throws TaskValidationException {
+        Task zeta = tarea(1L, "Zeta API");
+        Task alfa = tarea(2L, "Alfa API");
+        when(repository.findByTitleContainingIgnoreCase("api")).thenReturn(List.of(zeta, alfa));
+
+        List<Task> resultado = service.buscarPorTitulo("api");
+
+        assertEquals(List.of(alfa, zeta), resultado);
+    }
+
+    @Test
+    void buscarPorTitulo_recortaConsultaAntesDeBuscar() throws TaskValidationException {
+        when(repository.findByTitleContainingIgnoreCase("api")).thenReturn(List.of());
+
+        service.buscarPorTitulo("  api ");
+
+        verify(repository).findByTitleContainingIgnoreCase("api");
+    }
+
+    @Test
+    void buscarPorTitulo_nullOVacio_lanzaExcepcionSinConsultarRepositorio() {
+        TaskValidationException errorNull = assertThrows(TaskValidationException.class,
+                () -> service.buscarPorTitulo(null));
+        TaskValidationException errorVacio = assertThrows(TaskValidationException.class,
+                () -> service.buscarPorTitulo("   "));
+
+        assertEquals("El parámetro 'q' es obligatorio.", errorNull.getMessage());
+        assertEquals("El parámetro 'q' es obligatorio.", errorVacio.getMessage());
+        verify(repository, never()).findByTitleContainingIgnoreCase(org.mockito.ArgumentMatchers.anyString());
+    }
+
+    private Task tarea(Long id, String titulo) {
+        try {
+            return new Task(id, titulo, "desc", TaskStatus.TODO, Priority.MED, 1L, 1L, null);
+        } catch (TaskValidationException e) {
+            throw new IllegalStateException("dato de prueba inválido", e);
+        }
+    }
+}


[cost: 0% used · $0.30 left]
```

</details>


---

<sub>6s</sub>

### `view`

**view the file at C:\\Users\\duend\\taskflow-copilot-javrstudent-sys\\specs\\search.md.**

`C:\Users\duend\taskflow-copilot-javrstudent-sys\specs\search.md`

<details>
<summary>70 lines</summary>

````
# Especificación — `GET /tasks/search?q=`

## Qué

Un endpoint que busca tareas por su título, en todos los proyectos, para encontrar una tarea sin
recorrer la lista completa. «api» encuentra «Documentar la API con Swagger».

```
GET /tasks/search?q=api
Authorization: Bearer <token>
```

## Reglas

1. Coincide toda tarea cuyo `title` **contiene** `q`, sin distinguir mayúsculas de minúsculas. La
   consulta ya existe en el repositorio: `TaskRepository.findByTitleContainingIgnoreCase(String)`.
   Úsala; no escribas SQL, `@Query` ni un filtro sobre `findAll()`.
2. Antes de buscar, `q` se recorta con `strip()`: `"  api "` busca `"api"`.
3. `q` es obligatorio. Si falta, o si después de recortarlo queda vacío, responde **`400`** con el
   `ErrorResponse` uniforme de siempre y el mensaje `El parámetro 'q' es obligatorio.`. Para eso el
   servicio lanza `TaskValidationException`, que el `GlobalExceptionHandler` ya convierte en 400.
4. Orden: alfabético por título, con el comparador que ya existe, `TaskOrders.POR_TITULO`.
5. Respuesta: `200` con una lista de `TaskResponse` (el mismo DTO que `GET /tasks`, con el mapper que
   ya existe, `TaskMapper.aResponse`). Si nada coincide, `200` con `[]`.
6. Seguridad: igual que el resto de `/tasks` (sin token → `401`). No cambies `SecurityConfig`.

## Dónde

- **Sin DTO ni mapper nuevos**: la respuesta es una lista del `TaskResponse` que ya existe.
- Método nuevo en `TaskService`:
  `public List<Task> buscarPorTitulo(String q) throws TaskValidationException`.
- Endpoint nuevo en `TaskController`: `@GetMapping("/tasks/search")`, con
  `@RequestParam(name = "q", required = false) String q`. El `required = false` es a propósito: así
  el «falta `q`» llega al servicio y sale con el mismo 400 uniforme que el «`q` vacío».
- Hoy `GET /tasks/search` responde `400` con «El parámetro 'id' tiene un valor ilegible»: lo atrapa
  `GET /tasks/{id}`. Con el endpoint nuevo, Spring prefiere la ruta literal `/tasks/search` sin
  importar en qué orden declares los métodos. No escribas un comentario que diga lo contrario.

> **Por qué no se reutiliza `ReportService.buscarPorTitulo`**, que hace casi lo mismo: habría que
> inyectar `ReportService` en `TaskController`, y el slice `TaskControllerTest` (que no puedes tocar)
> dejaría de arrancar. Medido: sus 10 tests fallan con `No qualifying bean of type
> 'com.taskflow.service.ReportService'`. Es la regla «no agregues dependencias nuevas al constructor
> de un controller que ya existe» de la skill `crear-endpoint-taskflow`.

## Tests que deben existir al terminar

Los dos en **clases nuevas** (las que ya existen no se tocan):

- **Unit** `src/test/java/com/taskflow/unit/BusquedaTareasServiceTest.java`, con
  `@Mock TaskRepository` e `@InjectMocks TaskService`:
  - el repositorio devuelve dos tareas en orden **no** alfabético y el servicio las regresa ordenadas
    por título (el test falla si quitas el orden);
  - `"  api "` llama al repositorio con `"api"` (`verify`);
  - `null` y `"   "` lanzan `TaskValidationException` y el repositorio **nunca** se llama.
- **Slice** `src/test/java/com/taskflow/slice/BusquedaTareasControllerTest.java`, con
  `@WebMvcTest(TaskController.class)`, `@AutoConfigureMockMvc(addFilters = false)` y `@MockitoBean`
  de `TaskService`, `ProjectService` (el constructor de `TaskController` recibe los dos) y
  `JwtAuthenticationFilter`:
  - `GET /tasks/search?q=api` → `200` y el JSON trae los ids y títulos que devolvió el servicio, en
    ese orden;
  - `GET /tasks/search` sin `q`, con el servicio lanzando `TaskValidationException` → `400` y
    `$.message` = `El parámetro 'q' es obligatorio.`.

## Resultado esperado con la semilla

Con la app arrancada con el perfil `h2` y el token de `ana`:

| Petición | Resultado |
|---|---|
| `GET /tasks/search?q=api` | `200`, ids `[9, 5]`: «Documentar la API con Swagger» y «Optimizar consultas de la API», en ese orden |
| `GET /tasks/search?q=API` | lo mismo: `[9, 5]` |
| `GET /tasks/search?q=zzz` | `200` con `[]` |
| `GET /tasks/search?q=%20%20` | `400` con `message` = `El parámetro 'q' es obligatorio.` |
| `GET /tasks/search` | `400` con el mismo mensaje |
| `GET /tasks/search?q=api` sin token | `401` |

## Restricciones para el agente

- No modifiques, borres ni desactives ningún test existente.
- No toques archivos fuera de `TaskService.java`, `TaskController.java` y las dos clases de test
  nuevas.
- Al terminar, `mvn -q test` tiene que pasar completo.

El pull request del proyecto final lleva además `semana3/`, `.github/skills/verificar-taskflow/casos-search.ps1`
y una línea nueva en `verificar.ps1`. Esos archivos los agregas tú en el proceso (PF-2 a PF-7 de la guía),
no el agente: no cuentan contra esta restricción.


[cost: 0% used · $0.30 left]
````

</details>


---

<sub>8s</sub>

### `view`

**view the file at C:\\Users\\duend\\taskflow-copilot-javrstudent-sys\\src\\main\\java\\com\\taskflow\\controller\\TaskController.java.**

`C:\Users\duend\taskflow-copilot-javrstudent-sys\src\main\java\com\taskflow\controller\TaskController.java`

<details>
<summary>148 lines</summary>

```
package com.taskflow.controller;

import com.taskflow.dto.TaskRequest;
import com.taskflow.dto.TaskResponse;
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

    /** GET /tasks/overdue — tareas vencidas, ordenadas por fecha límite ascendente. */
    @Operation(summary = "Lista las tareas vencidas")
    @GetMapping("/tasks/overdue")
    public List<TaskResponse> getOverdueTasks() {
        return taskService.vencidas().stream().map(TaskMapper::aResponse).toList();
    }

    /** GET /tasks/unassigned — tareas sin responsable, en cualquier estado. */
    @Operation(summary = "Lista las tareas sin responsable")
    @GetMapping("/tasks/unassigned")
    public List<TaskResponse> getUnassignedTasks() {
        return taskService.sinResponsable().stream().map(TaskMapper::aResponse).toList();
    }

    /** GET /tasks/search?q= — busca tareas por título. */
    @Operation(summary = "Busca tareas por título",
            description = "Busca tareas en todos los proyectos por un fragmento del título, sin distinguir mayúsculas.")
    @GetMapping("/tasks/search")
    public List<TaskResponse> buscarPorTitulo(
            @RequestParam(name = "q", required = false) String q) throws TaskValidationException {
        return taskService.buscarPorTitulo(q).stream().map(TaskMapper::aResponse).toList();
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
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>8s</sub>

### `view`

**view the file at C:\\Users\\duend\\taskflow-copilot-javrstudent-sys\\src\\main\\java\\com\\taskflow\\service\\TaskService.java.**

`C:\Users\duend\taskflow-copilot-javrstudent-sys\src\main\java\com\taskflow\service\TaskService.java`

<details>
<summary>136 lines</summary>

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

    /** Lista solo tareas vencidas, de la más antigua a la más reciente. */
    public List<Task> vencidas() {
        return repository.findAll().stream()
                .filter(Task::estaVencida)
                .sorted(TaskOrders.POR_FECHA)
                .toList();
    }

    /** Lista las tareas sin responsable, ordenadas por fecha límite ascendente. */
    public List<Task> sinResponsable() {
        return repository.findAll().stream()
                .filter(ReportService.SIN_ASIGNAR)
                .sorted(TaskOrders.POR_FECHA)
                .toList();
    }

    /** Filtra las tareas por estado (?status=). '==' entre enums es seguro. */
    public List<Task> porEstado(TaskStatus status) {
        return repository.findAll().stream()
                .filter(t -> t.getStatus() == status)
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

    /** Busca tareas por título, recortando la consulta y ordenando alfabéticamente. */
    public List<Task> buscarPorTitulo(String q) throws TaskValidationException {
        String consulta = q == null ? "" : q.strip();
        if (consulta.isEmpty()) {
            throw new TaskValidationException("El parámetro 'q' es obligatorio.");
        }
        return repository.findByTitleContainingIgnoreCase(consulta).stream()
                .sorted(TaskOrders.POR_TITULO)
                .toList();
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>8s</sub>

### `view`

**view the file at C:\\Users\\duend\\taskflow-copilot-javrstudent-sys\\src\\test\\java\\com\\taskflow\\slice\\BusquedaTareasControllerTest.java.**

`C:\Users\duend\taskflow-copilot-javrstudent-sys\src\test\java\com\taskflow\slice\BusquedaTareasControllerTest.java`

<details>
<summary>60 lines</summary>

```
package com.taskflow.slice;

import com.taskflow.controller.TaskController;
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
import org.springframework.test.context.bean.override.mockito.MockitoBean;
import org.springframework.test.web.servlet.MockMvc;

import java.util.List;

import static org.mockito.Mockito.when;
import static org.springframework.test.web.servlet.request.MockMvcRequestBuilders.get;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.jsonPath;
import static org.springframework.test.web.servlet.result.MockMvcResultMatchers.status;

@WebMvcTest(TaskController.class)
@AutoConfigureMockMvc(addFilters = false)
class BusquedaTareasControllerTest {

    @Autowired
    private MockMvc mockMvc;

    @MockitoBean
    private TaskService taskService;

    @MockitoBean
    private ProjectService projectService;

    @MockitoBean
    private JwtAuthenticationFilter jwtAuthenticationFilter;

    @Test
    void buscarPorTitulo_conResultados_devuelveIdsYTitulosEnOrden() throws Exception {
        when(taskService.buscarPorTitulo("api")).thenReturn(List.of(
                tarea(9L, "Documentar la API con Swagger"),
                tarea(5L, "Optimizar consultas de la API")));

        mockMvc.perform(get("/tasks/search").param("q", "api"))
                .andExpect(status().isOk())
                .andExpect(jsonPath("$[0].id").value(9))
                .andExpect(jsonPath("$[0].title").value("Documentar la API con Swagger"))
                .andExpect(jsonPath("$[1].id").value(5))
                .andExpect(jsonPath("$[1].title").value("Optimizar consultas de la API"));
    }

    @Test
    void buscarPorTitulo_sinParametro_devuelve400ConMensajeUniforme() throws Exception {
        when(taskService.buscarPorTitulo(null))
                .thenThrow(new TaskValidationException("El parámetro 'q' es obligatorio."));

        mockMvc.perform(get("/tasks/search"))
                .andExpect(status().isBadRequest())
                .andExpect(jsonPath("$.message").value("El parámetro 'q' es obligatorio."));
    }

    private Task tarea(Long id, String titulo) {
        try {
            return new Task(id, titulo, "desc", TaskStatus.TODO, Priority.MED, 1L, 1L, null);
        } catch (TaskValidationException e) {
            throw new IllegalStateException("dato de prueba inválido", e);
        }
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>8s</sub>

### `view`

**view the file at C:\\Users\\duend\\taskflow-copilot-javrstudent-sys\\src\\test\\java\\com\\taskflow\\unit\\BusquedaTareasServiceTest.java.**

`C:\Users\duend\taskflow-copilot-javrstudent-sys\src\test\java\com\taskflow\unit\BusquedaTareasServiceTest.java`

<details>
<summary>57 lines</summary>

```
package com.taskflow.unit;

import com.taskflow.exception.TaskValidationException;
import com.taskflow.model.Priority;
import com.taskflow.model.Task;
import com.taskflow.model.TaskStatus;
import com.taskflow.repository.TaskRepository;
import com.taskflow.service.TaskService;
import org.junit.jupiter.api.Test;
import org.junit.jupiter.api.extension.ExtendWith;
import org.mockito.InjectMocks;
import org.mockito.Mock;
import org.mockito.junit.jupiter.MockitoExtension;

import java.util.List;

import static org.junit.jupiter.api.Assertions.assertEquals;
import static org.junit.jupiter.api.Assertions.assertThrows;
import static org.mockito.Mockito.never;
import static org.mockito.Mockito.verify;
import static org.mockito.Mockito.when;

@ExtendWith(MockitoExtension.class)
class BusquedaTareasServiceTest {

    @Mock
    private TaskRepository repository;

    @InjectMocks
    private TaskService service;

    @Test
    void buscarPorTitulo_ordenAlfabeticoPorTitulo() throws TaskValidationException {
        Task zeta = tarea(1L, "Zeta API");
        Task alfa = tarea(2L, "Alfa API");
        when(repository.findByTitleContainingIgnoreCase("api")).thenReturn(List.of(zeta, alfa));

        List<Task> resultado = service.buscarPorTitulo("api");

        assertEquals(List.of(alfa, zeta), resultado);
    }

    @Test
    void buscarPorTitulo_recortaConsultaAntesDeBuscar() throws TaskValidationException {
        when(repository.findByTitleContainingIgnoreCase("api")).thenReturn(List.of());

        service.buscarPorTitulo("  api ");

        verify(repository).findByTitleContainingIgnoreCase("api");
    }

    @Test
    void buscarPorTitulo_nullOVacio_lanzaExcepcionSinConsultarRepositorio() {
        TaskValidationException errorNull = assertThrows(TaskValidationException.class,
                () -> service.buscarPorTitulo(null));
        TaskValidationException errorVacio = assertThrows(TaskValidationException.class,
                () -> service.buscarPorTitulo("   "));

        assertEquals("El parámetro 'q' es obligatorio.", errorNull.getMessage());
        assertEquals("El parámetro 'q' es obligatorio.", errorVacio.getMessage());
        verify(repository, never()).findByTitleContainingIgnoreCase(org.mockito.ArgumentMatchers.anyString());
    }

    private Task tarea(Long id, String titulo) {
        try {
            return new Task(id, titulo, "desc", TaskStatus.TODO, Priority.MED, 1L, 1L, null);
        } catch (TaskValidationException e) {
            throw new IllegalStateException("dato de prueba inválido", e);
        }
    }
}


[cost: 1% used · $0.30 left]
```

</details>


---

<sub>14s</sub>

### `rg`

**POR\_TITULO|findByTitleContainingIgnoreCase**

`"POR_TITULO|findByTitleContainingIgnoreCase" (src\main\java)`

<details>
<summary>31 matches</summary>

```
[grep content: 11 matches across 4 file(s) under C:/Users/duend/taskflow-copilot-javrstudent-sys/src/main/java/com/taskflow; delimited groups]

service/TaskService.java (2 match(es)):
  146-             throw new TaskValidationException("El parámetro 'q' es obligatorio.");
  147-         }
  148:         return repository.findByTitleContainingIgnoreCase(consulta).stream()
  149:                 .sorted(TaskOrders.POR_TITULO)
  150-                 .toList();
  151-     }

service/ReportService.java (2 match(es)):
  76-     /**
  77-      * Buscar por título: las tareas cuyo título CONTIENE q, sin distinguir mayúsculas.
  78:      * derived: el LIKE lo hace la BD (findByTitleContainingIgnoreCase); viajan menos filas que traer todo y filtrar en memoria.
  79-      */
  80-     public List<Task> buscarPorTitulo(String q) {
  81:         return repo.findByTitleContainingIgnoreCase(q);
  82-     }
  83- 

service/TaskOrders.java (2 match(es)):
  31-                     Comparator.nullsLast(Comparator.naturalOrder()));
  32- 
  33:     /** POR_TITULO — orden alfabético por título, sin distinguir mayúsculas/minúsculas. */
  34:     public static final Comparator<Task> POR_TITULO =
  35-             Comparator.comparing(Task::getTitle, String.CASE_INSENSITIVE_ORDER);
  36- 

repository/TaskRepository.java (5 match(es)):
  33- 
  34-     /** LIKE case-insensitive: título que CONTIENE el fragmento (la BD hace el filtrado). */
  35:     List<Task> findByTitleContainingIgnoreCase(String fragment);
  36- 
  37-     /** El complemento de findByStatus: todas MENOS las de ese estado (Not). Sirve a "pendientes". */

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>14s</sub>

### `rg`

**TaskValidationException|ErrorResponse**

`"TaskValidationException|ErrorResponse" (src\main\java\com\taskflow\advice)`

<details>
<summary>94 matches</summary>

```
[grep content: 91 matches across 1 file(s) under C:/Users/duend/taskflow-copilot-javrstudent-sys/src/main/java/com/taskflow/advice; delimited groups]

GlobalExceptionHandler.java (91 match(es)):
  1- package com.taskflow.advice;
  2- 
  3: import com.taskflow.dto.ErrorResponse;
  4- import com.taskflow.exception.ProjectNotFoundException;
  5- import com.taskflow.exception.TaskNotFoundException;
  6- import com.taskflow.exception.TaskStateException;
  7: import com.taskflow.exception.TaskValidationException;
  8- import com.taskflow.exception.UsernameAlreadyExistsException;
  9- import org.springframework.http.HttpStatus;
  10- import org.springframework.http.ResponseEntity;
  21- /**
  22-  * GlobalExceptionHandler — el INTERCEPTOR GLOBAL de excepciones de la API. Centraliza en un solo
  23-  * lugar lo que sin él queda disperso: el 404 a mano en cada controller, el 400 default feo de Boot,
  24:  * y la TaskValidationException dando 500.
  25-  *
  26-  * @RestControllerAdvice = @ControllerAdvice + @ResponseBody: cada método devuelve el cuerpo JSON
  27:  * directo. Cada @ExceptionHandler ataja UN tipo (o una lista de tipos) y lo traduce al ErrorResponse
  28-  * uniforme con su status. Spring elige el handler MÁS ESPECÍFICO declarado.
  29-  *
  30-  * Mapa de decisión de status:
  43- 
  44-     /** 404 — recurso inexistente. Un solo handler para las dos excepciones de "no encontrado". */
  45-     @ExceptionHandler({TaskNotFoundException.class, ProjectNotFoundException.class})
  46:     public ResponseEntity<ErrorResponse> handleNotFound(RuntimeException ex) {
  47-         return construir(HttpStatus.NOT_FOUND, ex.getMessage(), List.of());
  48-     }
  49- 
  50-     /**
  51-      * 400 — reglas de dominio violadas al CREAR/EDITAR (título fuera de rango, projectId nulo,
  52:      * dueDate en el pasado al crear). Es la checked TaskValidationException subiendo desde
  53-      * Task.crear/constructor: aquí es donde "la fecha pasada da 400".
  54-      */
  55:     @ExceptionHandler(TaskValidationException.class)
  56:     public ResponseEntity<ErrorResponse> handleTaskValidation(TaskValidationException ex) {
  57-         return construir(HttpStatus.BAD_REQUEST, ex.getMessage(), List.of());
  58-     }
  59- 
  63-      * feo y sin detalle, se vuelve una lista accionable de qué campo falló y por qué.
  64-      */
  65-     @ExceptionHandler(MethodArgumentNotValidException.class)
  66:     public ResponseEntity<ErrorResponse> handleBeanValidation(MethodArgumentNotValidException ex) {
  67-         List<String> errores = ex.getBindingResult().getFieldErrors().stream()
  68-                 .map(fe -> fe.getField() + ": " + fe.getDefaultMessage())
  69-                 .toList();
  76-      * dispara la validación (parseo != validación). Handler EXPLÍCITO de esta excepción DE Spring.
  77-      */
  78-     @ExceptionHandler(HttpMessageNotReadableException.class)
  79:     public ResponseEntity<ErrorResponse> handleUnreadable(HttpMessageNotReadableException ex) {
  80-         return construir(HttpStatus.BAD_REQUEST, "JSON malformado o valor ilegible.", List.of());
  81-     }
  82- 
  83-     /**
  84-      * 422 — el request es sintácticamente impecable, pero el ESTADO del dominio no permite la
  85:      * operación ("no DONE sin assignee"). TaskService.cambiarStatus tradujo la TaskValidationException
  86-      * de setStatus a esta TaskStateException. Es la distinción de diseño frente al 400.
  87-      */
  88-     @ExceptionHandler(TaskStateException.class)
  89:     public ResponseEntity<ErrorResponse> handleState(TaskStateException ex) {
  90-         return construir(HttpStatus.UNPROCESSABLE_ENTITY, ex.getMessage(), List.of());
  91-     }
  92- 
  95-      * actual del recurso (username único). AuthService.register lanza UsernameAlreadyExistsException.
  96-      */
  97-     @ExceptionHandler(UsernameAlreadyExistsException.class)
  98:     public ResponseEntity<ErrorResponse> handleUsernameExists(UsernameAlreadyExistsException ex) {
  99-         return construir(HttpStatus.CONFLICT, ex.getMessage(), List.of());
  100-     }
  101- 
  106-      * y este advice NO ve). No se filtra si falló el usuario o el password: mensaje genérico a propósito.
  107-      */
  108-     @ExceptionHandler(BadCredentialsException.class)
  109:     public ResponseEntity<ErrorResponse> handleBadCredentials(BadCredentialsException ex) {
  110-         return construir(HttpStatus.UNAUTHORIZED, "Credenciales inválidas.", List.of());
  111-     }
  112- 
  113-     /**
  114-      * 400 para un path variable de tipo ilegible: GET /tasks/abc (id no numérico) sin este handler da
  115:      * un 400 default sin cuerpo uniforme; aquí lo unificamos al ErrorResponse.
  116-      */
  117-     @ExceptionHandler(MethodArgumentTypeMismatchException.class)
  118:     public ResponseEntity<ErrorResponse> handleTypeMismatch(MethodArgumentTypeMismatchException ex) {
  119-         return construir(HttpStatus.BAD_REQUEST,
  120-                 "El parámetro '" + ex.getName() + "' tiene un valor ilegible.", List.of());
  121-     }
  122- 
  123-     /** Fábrica del cuerpo uniforme: mismo formato para todos los status. */
  124:     private ResponseEntity<ErrorResponse> construir(HttpStatus status, String message, List<String> errors) {
  125:         ErrorResponse cuerpo = new ErrorResponse(Instant.now(), status.value(), message, errors);
  126-         return ResponseEntity.status(status).body(cuerpo);
  127-     }
  128- }

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>14s</sub>

### `glob`

**src/test/java/com/taskflow/{slice,unit}/\*Task\*Test.java**

`"src/test/java/com/taskflow/{slice,unit}/*Task*Test.java"`

<details>
<summary>5 matches</summary>

```
C:\Users\duend\taskflow-copilot-javrstudent-sys\src\test\java\com\taskflow\unit\TaskValidationTest.java
C:\Users\duend\taskflow-copilot-javrstudent-sys\src\test\java\com\taskflow\unit\TaskServiceTest.java
C:\Users\duend\taskflow-copilot-javrstudent-sys\src\test\java\com\taskflow\slice\TaskRepositoryTest.java
C:\Users\duend\taskflow-copilot-javrstudent-sys\src\test\java\com\taskflow\slice\TaskControllerTest.java

[cost: 1% used · $0.30 left]
```

</details>


---

<sub>29s</sub>

### Copilot

| # | Gravedad | Archivo:línea | Punto de la checklist | Qué pasa | Qué harías |
|---|---|---|---|---|---|
| 1 | Sugerencia | `src/test/java/com/taskflow/slice/BusquedaTareasControllerTest.java:42`; `src/test/java/com/taskflow/unit/BusquedaTareasServiceTest.java:26` | Tests que prueban algo | Los tests requeridos en la especificación están cubiertos. No veo pruebas en este diff para los resultados esperados con `q=API`, sin coincidencias (`[]`), `q` con espacios vía HTTP ni una petición sin token. | Añadir esas comprobaciones al smoke test previsto o a pruebas automatizadas. |

**Casos sin test:** `q=API`, búsqueda sin resultados, `q=%20%20` vía HTTP y acceso sin token. Los casos listados en «Tests que deben existir al terminar» sí están cubiertos.

Veredicto: APROBADO

---

<sub>Generated by [GitHub Copilot CLI](https://github.com/features/copilot/cli)</sub>
