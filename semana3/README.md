# Proyecto final · Semana 3 · GitHub Copilot

**Alumno:** `Jaime Alexis Velázquez Rayón` · **Usuario de GitHub:** `javrstudent-sys`

## 1. Qué construí


|     | Feature                                           | Especificación                          |
| --- | ------------------------------------------------- | --------------------------------------- |
| [X] | `GET /tasks/search?q=` — buscar tareas por título | [`specs/search.md`](../specs/search.md) |


## 2. El pull request

- **URL del PR (mergeado):** `https://github.com/javrstudent-sys/taskflow-copilot-javrstudent-sys/pull/5`
- **Commit del merge en `main`:** `3812752 Merge pull request #5 from javrstudent-sys/feature/search`
- **Comentarios de Copilot code review:** `0`

## 3. Cómo lo hice

| Paso              | Qué hice                                                   | Evidencia                                                                                                 |
| ----------------- | ---------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| Rama y spec       | `git switch -c feature/search` y copié la spec a `specs/`  | `git log --oneline main..feature/search` (antes del merge)                                                |
| Implementación    | `copilot -p "/crear-endpoint-taskflow …"` con `gpt-6-luna` | `semana3/sesion-implementacion.md` (tiene la línea `Skill "crear-endpoint-taskflow" loaded successfully`) |
| Revisión          | agente `revisor` sobre `semana3/proyecto-final.diff`       | `semana3/revision.md` (termina con `Veredicto: APROBADO`)                                                 |
| Tests             | `mvn test` en verde                                        | `Tests run: 83, Failures: 0, Errors: 0, Skipped: 0`                                                       |
| Comprobación REST | `verificar.ps1` con `casos-search.ps1`                     | sección 5 de este documento                                                                               |
| Code review       | Copilot en el PR                                           | la pestaña *Files changed* del PR                                                                         |

## 4. Qué hizo el agente y qué corregí yo


| #   | Qué hizo mal el agente (archivo)                                                                                                        | Quién lo detectó                                  | Cómo quedó corregido                           |
| --- | --------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------- | ---------------------------------------------- |
| —   | No se detectaron errores ni hallazgos bloqueantes (`Veredicto: APROBADO` del `revisor` y `0` problemas abiertos en Copilot code review) | `revisor` / Copilot code review / `verificar.ps1` | No requirió correcciones adicionales en `src/` |

**Lo que el agente hizo bien a la primera:** Implementó el endpoint `GET /tasks/search?q=` en `TaskController.java` y `TaskService.java`, junto con las pruebas unitarias y de slice en `BusquedaTareasServiceTest.java` y `BusquedaTareasControllerTest.java`, pasando los 83 tests de Maven y las 14 comprobaciones REST sin tocar el código generado.

## 5. Comprobaciones REST

```text
Repositorio: C:\Users\duend\taskflow-copilot-javrstudent-sys
URL de la app: http://127.0.0.1:8080
Empaquetando con Maven (mvn -q package -DskipTests), tarda unos segundos...
App arrancando (PID 20632). Esperando a que /info responda...
App lista en 5 s.
[OK]   GET /tasks/overdue devuelve solo la tarea 7
[OK]   GET /tasks/unassigned devuelve las tareas 4 y 6
[OK]   GET /projects/1/summary
[OK]   GET /projects/2/summary
[OK]   GET /projects/3/summary
[OK]   GET /projects/99/summary responde 404
[OK]   GET /projects/1/summary sin token responde 401
[OK]   GET /tasks/search?q=api devuelve 9 y 5, en ese orden
[OK]   GET /tasks/search?q=API devuelve lo mismo (no distingue mayúsculas)
[OK]   GET /tasks/search?q=zzz devuelve 200 con []
[OK]   GET /tasks/search?q=(espacios) responde 400 con el mensaje de la spec
[OK]   GET /tasks/search sin q responde 400 con el mensaje de la spec
[OK]   GET /tasks/search sin token responde 401
App detenida (PID 20632).
[OK]   App apagada: el puerto 8080 ya no responde
RESULTADO: 14/14 OK
```

## 6. Créditos de la semana

| Qué                                                                                       | AI credits |
| ----------------------------------------------------------------------------------------- | ---------- |
| Usados en diciembre según github.com (incluye semanas anteriores si usaste Copilot antes) | `208`      |
| Implementación con la skill (`AI Credits` del PF-2)                                       | `1.09`     |
| Revisión del `revisor` (`AI Credits` del PF-3)                                            | `0.47`     |
| Correcciones del PF-4 y del PF-6, si hubo (`AI Credits`)                                  | `0`        |
