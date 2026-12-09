# Proyecto final · Semana 3 · GitHub Copilot

**Alumno:** `josue leonardo ojeda morales` · **Usuario de GitHub:** `josu989`

## 1. Qué construí

| | Feature | Especificación |
|---|---|---|
| [x] | `PATCH /tasks/{id}/assignee` — cambiar el responsable | [`specs/assignee.md`](../specs/assignee.md) |

## 2. El pull request

- **URL del PR (mergeado):** `https://github.com/josu989/taskflow-copilot-josu989/pull/6`
- **Commit del merge en `main`:** `d7b9c58 (HEAD -> main, origin/main, origin/HEAD) Merge pull request #6 from josu989/feature/assignee`
- **Comentarios de Copilot code review:** `2`

## 3. Cómo lo hice

| Paso | Qué hice | Evidencia |
|---|---|---|
| Rama y spec | `git switch -c feature/assignee` y copié la spec a `specs/` | `git log --oneline main..feature/assignee` (antes del merge) |
| Implementación | `copilot -p "/crear-endpoint-taskflow …"` con `gpt-6-luna` | `semana3/sesion-implementacion.md` (tiene la línea `Skill "crear-endpoint-taskflow" loaded successfully`) |
| Revisión | agente `revisor` sobre `semana3/proyecto-final.diff` | `semana3/revision.md` (termina con `Veredicto: CAMBIOS PEDIDOS`) |
| Tests | `mvn test` en verde | `Tests run: 86, Failures: 0, Errors: 0, Skipped: 0` |
| Comprobación REST | `verificar.ps1` con `casos-assignee.ps1` | sección 5 de este documento |
| Code review | Copilot en el PR | la pestaña *Files changed* del PR |

## 4. Qué hizo el agente y qué corregí yo

| # | Qué hizo mal el agente (archivo) | Quién lo detectó | Cómo quedó corregido |
|---|---|---|---|
| 1 | `No vi realemnete que que hiciera algo mal el agente, primero ejecutava el revisro y el test para ver si sigui bien las reglas` | `revisor / Copilot review / test` | `N/A` |

**Lo que el agente hizo bien a la primera** (una o dos líneas): `ni uno`

## 5. Comprobaciones REST

```text
RESULTADO: 16/16 OK
```

## 6. Créditos de la semana

| Qué | AI credits |
|---|---|
| Usados en diciembre según github.com (incluye semanas anteriores si usaste Copilot antes) | `636.4` |
| Implementación con la skill (`AI Credits` del PF-2) | `2.8` |
| Revisión del `revisor` (`AI Credits` del PF-3) | `1` |
| Correcciones del PF-4 y del PF-6, si hubo (`AI Credits`) | `0` |
