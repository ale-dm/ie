# Inazuma Eleven Mobile — instrucciones del proyecto

Diseño y datos de un juego móvil de colección y combate por turnos de Inazuma Eleven, al estilo Madfut. De momento no hay app: hay documento de diseño, datos y los scripts de Python que calculan las cartas. Todo en español.

- `docs/`: diseño, decisiones y preguntas abiertas. `data/fuentes/`: datos originales. `data/stats/` y `data/cartas/`: generados. `data/schemas/`: formato.
- `scripts/`: `stats_cartas.py` → `cribar_cartas.py` → `ejemplos_cartas.py`, en ese orden.

## Quién hace qué

Se trabaja desde T3 Code con dos papeles:

- **Claude, orquestador**: habla con el usuario, decide y encarga con la skill `tarea`. No escribe código, ni usa subagentes de Claude salvo que el usuario los pida.
- **DeepSeek, `programador`** (`.opencode/agents/programador.md`, en OpenCode Go): hace la tarea entera, de buscar a abrir la PR.

Para un cambio evidente, el usuario puede hablar directamente con el `programador`, sin Claude. Delicado, a revisar entero: la fórmula o las decisiones de diseño.

## Skills

Viven en `.claude/skills/` y las leen Claude Code y OpenCode. Quien hace el trabajo carga las que toquen antes de editar, y solo esas.

Las de la tabla son comunes a varios proyectos: enlaces a la copia del servidor donde se trabaja (`/home/dev/skills-comunes`), y se cambian allí. Fuera de él no están: sigue `CONTRIBUTING.md`.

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
- Para proponer tareas, mira también `docs/pendientes.md`.

Si un dato importa, compruébalo en el código: la documentación puede ir por detrás.

## Reglas

- **`docs/GDD.md` manda y lo escribe el autor.** No añadas reglas, números ni mecánicas inventadas: lo que no define va a `pendientes.md` como pregunta, sin proponer valores.
- Al decidir algo: fila en `decisiones.md`, fuera de `pendientes.md` y al día en `GDD.md`.
- Lo de Madfut y Pacybits va a `docs/referencias/`, siempre con su fuente.
- `data/fuentes/` no se edita. Lo generado se cambia desde los scripts y se vuelve a generar entero.
- Los CSV y JSON son enormes: consulta con un script, no los abras enteros.
- En una issue, las decisiones abiertas de diseño van como pregunta, sin proponer valores.

## Comprobar

`python3 -m py_compile scripts/*.py`. Si cambias una fórmula, regenera y enseña cuántas cartas cambian y cinco ejemplos antes y después.

## Si algo falla

Pide la carta o el jugador concreto y compáralo con su fuente en `data/fuentes/`.

## Release

La versión vive solo en el tag. Subir a `main` no despliega nada.

## Antes de dar un cambio por terminado

- ¿Contradice alguna fila de `decisiones.md`?
- ¿Los datos generados cumplen `data/schemas/`?
- ¿Está todo regenerado con los mismos scripts?
- El cambio, en `docs/CHANGELOG.md`.
- `decisiones.md`, `pendientes.md` y `GDD.md` dicen lo mismo.
- En la PR, una línea por cada punto que aplique.

## Seguridad

- Los datos vienen de otros proyectos: mantén su procedencia en `docs/referencias/`.
- No leas, imprimas ni subas secretos: `.env` no, `.env.example` sí.
- Nada de `git reset --hard`, `git clean`, borrados recursivos ni publicar paquetes sin permiso explícito.
- Nunca push directo a `main` ni a `developer`.
