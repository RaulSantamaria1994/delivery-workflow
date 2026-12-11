---
name: check-status
description: "Resume rama, modo, token del forge, requisitos y cambios sin commit antes de elegir el momento. Úsala al empezar una tarea o cuando el flujo necesite comprobar el estado."
---

### Herramienta: CHECK_STATUS

- **Descripción**: Úsala cuando necesites saber la rama actual, la rama base, el modo de trabajo, si hay cambios sin commit, si la rama sigue a un remoto, si el `.env` del proyecto tiene el token del forge, de qué cuenta es, si está Node 24+, si OpenCode es 2.4.3 o superior cuando hay CLI, y si los agentes tienen modelo.

- **Comando de Terminal**: `bash "<carpeta de esta skill>/scripts/check-status.sh"`

El comando se lanza desde la raíz del repositorio git. La carpeta de esta skill es la que contiene este `SKILL.md`. Rutas por herramienta: `delivery-workflow/references/tool-paths.md`.

#### Especificación de Argumentos

No recibe argumentos.

#### Reglas de Invocación Críticas

- **Procesamiento de respuestas**: El script escribe, en este orden, el repositorio, la rama, la rama base, el modo (`Mode:`, y en simple mode `Rama por defecto:`), el token de GitHub y GitHub CLI (en GitLab, `Forge:` con el host, el token de GitLab y la cuenta), Node, OpenCode solo si la herramienta activa es opencode y el comando está en el PATH (`OpenCode:`: la versión, o que hace falta 2.4.3 o superior), los modelos de los agentes de la herramienta activa (`Modelos:`: sin configurar, configurado o desincronizado; si no se detecta la herramienta, dice cómo fijar `GIT_WORKFLOW_TOOL`), el remoto con los commits por subir y por bajar, el último commit, la pull request abierta de esta rama si hay token (número, `reviewDecision` e issue de `Closes #N`), los ficheros preparados, los modificados sin preparar y los que no tienen seguimiento. Si el código de salida no es 0, lee el error y comunícalo. Toma la rama y los ficheros solo de la salida del script. Si la línea de la pull request dice `CHANGES_REQUESTED` y una issue, el momento es cambios pedidos.
- **Modo**: Sale de `.delivery-workflow.yml`, en la raíz de `origin/staging` (sin `staging` en `origin`, de la rama base de `origin`), y no de la copia local: da igual la rama en la que se esté. Lleva una sola línea `mode: team` o `mode: simple`, con comillas o comentarios si se quiere. Sin fichero, el modo es `team`; si el fichero solo está en la copia local, la línea lo dice. `Mode: team` y `Mode: simple` son las dos líneas correctas: cualquier otra dice qué falta, y el flujo para. En simple mode, la línea `Pull request:` es la abierta de `staging` a la rama por defecto, se esté en la rama que se esté; si dice «no se pudo consultar», no des por hecho que no hay ninguna.
- **Si una línea avisa de algo** (falta o rechazo del token, error de `Forge:`, red bloqueada, falta `gh`, `curl` o Node 24+, `gh` antiguo, `Modelos:` sin configurar o desincronizado, `OpenCode:` antiguo, fork de GitLab o rama base sin detectar): lee `references/errors.md` y sigue el caso que aplica. Con la salida limpia no hace falta leerla.
