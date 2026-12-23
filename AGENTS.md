# Inazuma Eleven Mobile — instrucciones del proyecto

Diseño y datos de un juego móvil de colección y combate por turnos de Inazuma Eleven, al estilo Madfut. De momento no hay app: hay documento de diseño, datos y los scripts de Python que calculan las cartas. Todo en español.

- `docs/`: diseño, decisiones y preguntas abiertas. `data/fuentes/`: datos originales. `data/stats/` y `data/cartas/`: generados. `data/schemas/`: formato.
- `scripts/`: `stats_cartas.py` → `cribar_cartas.py` → `ejemplos_cartas.py`, en ese orden.

## Quién hace qué

Se trabaja desde T3 Code con dos papeles:

- **Claude, orquestador**: habla con el usuario, decide y encarga. No escribe código.
- **DeepSeek, `programador`** (`.opencode/agents/programador.md`, en OpenCode Go): hace la tarea entera, de buscar a abrir la PR. Si eres tú, salta a [Skills](#skills).

Para un cambio evidente, el usuario puede hablar directamente con el `programador`, sin Claude.

### Si eres Claude

Para hacer una tarea o elegir la siguiente, carga la skill `tarea` (`/tarea`): trae el orden y la plantilla del encargo.

1. **Gasta poco contexto.** Abre como mucho 2 o 3 ficheros; si hace falta buscar más, que lo haga el `programador`.
2. **Encarga con `delegate_task`**, con `target`: `{ "providerInstanceId": "opencode", "model": "opencode-go/deepseek-v4.1-flash", "options": { "variant": "high" } }`. Una tarea, un encargo; en paralelo solo si son independientes y con `isolation: "worktree"`. No uses subagentes de Claude salvo que el usuario los pida.
3. **El encargo se entiende solo**: el `programador` no ve la conversación. T3 ya lo arranca con su rol (`default_agent` en `opencode.json`), pero en `full-access` no cuentes con los permisos de su cabecera.
4. **Espera el aviso de T3**, sin consultar el estado. Al terminar, lee el diff una vez: entero si toca la fórmula o las decisiones de diseño; si es enorme, las partes delicadas. No repitas sus pruebas si el CI está verde.
5. **Si hay fallos, una ronda de correcciones** con la lista completa. Si sigue mal, replantea el encargo.
6. Si OpenCode Go falla o se queda sin cuota, dilo y pregunta; no cambies de modelo ni programes tú.

## Skills

Viven en `.claude/skills/` y las leen Claude Code y OpenCode. Quien hace el trabajo carga las que toquen antes de editar, y solo esas.

| Tema | Skill |
|---|---|
| Encargar una tarea de principio a fin (solo Claude) | `tarea` |
| Investigar un fallo (solo Claude) | `fallo` |
| Apuntar una idea como issue (solo Claude) | `idea` |
| Pruebas manuales pendientes (solo Claude) | `probar` |
| Documentación (y al cerrar cualquier cambio) | `docs-proyecto` |
| Rama, commit y PR | `git-pr` |
| Release, versión, tag, subir a `main` | `release` |

Crea una skill técnica cuando un tema tenga reglas que se repiten o un fallo que ya ha pasado dos veces, no antes. Añade aquí su fila.

## Dónde mirar

- `docs/SIGUIENTES_PASOS.md`: estado, prioridades y decisiones abiertas. `docs/planificacion/ERRORES.md` y `DEUDA_TECNICA.md`: problemas conocidos. `TAREAS.md`: lo que hay que hacer o probar a mano.
- `docs/CHANGELOG.md`: qué ha cambiado. `CONTRIBUTING.md`: ramas, PR y releases.
- `docs/GDD.md`: el diseño. `docs/decisiones.md`: lo decidido. `docs/pendientes.md`: lo que falta por decidir.
- `docs/formula-stats.md`: cómo se calculan ATT, CTL y DEF.

Si un dato importa, compruébalo en el código: la documentación puede ir por detrás.

## Reglas

- **`docs/GDD.md` manda y lo escribe el autor.** No añadas reglas, números ni mecánicas inventadas: lo que no define va a `pendientes.md` como pregunta, sin proponer valores.
- Al decidir algo: fila en `decisiones.md`, fuera de `pendientes.md` y al día en `GDD.md`.
- Lo de Madfut y Pacybits va a `docs/referencias/`, siempre con su fuente.
- `data/fuentes/` no se edita. Lo generado se cambia desde los scripts y se vuelve a generar entero.
- Los CSV y JSON son enormes: consulta con un script, no los abras enteros.

## Comprobar

`python3 -m py_compile scripts/*.py`. Si cambias una fórmula, regenera y enseña cuántas cartas cambian y cinco ejemplos antes y después.

## Antes de dar un cambio por terminado

- ¿Contradice alguna fila de `decisiones.md`?
- ¿Los datos generados cumplen `data/schemas/`?
- ¿Está todo regenerado con los mismos scripts?
- El cambio, en `docs/CHANGELOG.md`.
- En la PR, una línea por cada punto que aplique.

## Seguridad

- Los datos vienen de otros proyectos: mantén su procedencia en `docs/referencias/`.
- No leas, imprimas ni subas secretos: `.env` no, `.env.example` sí.
- Nada de `git reset --hard`, `git clean`, borrados recursivos ni publicar paquetes sin permiso explícito.
- Nunca push directo a `main` ni a `developer`.
