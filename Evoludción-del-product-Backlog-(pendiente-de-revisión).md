## Del backlog inicial al alcance del Sprint Final

En el primer sprint registramos las historias que definían el producto. A medida que desarrollamos la aplicación, algunas historias se incorporaron a otras, otras cambiaron de estimación y también se añadieron propuestas que quedaron fuera del producto implementado. Esta página reconstruye los cambios principales hasta el 6 de diciembre de 2026 a partir de las revisiones de sprint, las fichas de las HU y el historial de `main`.

### Cambios documentados

| Cuándo | Historias | Qué cambió y por qué | Evidencia |
|---|---|---|---|
| Sprint 1 · 18 sep.–2 oct. | Backlog inicial | Las issues #1–#20 recogieron las primeras necesidades del planificador. Durante la revisión ya se identificaron dificultades para separar historias cuando una funcionalidad dependía de otra o se solapaba con ella. | [Revisión del Sprint 1](Sprint-1) |
| 23 nov. | HU03 → HU04 | El registro de exámenes dejó de estimarse como una historia independiente. El alta, la edición y la eliminación quedaron dentro de HU04 junto con las tareas y entregas. También cambió un requisito: inicialmente se pedía introducir a mano la importancia del examen; la ficha revisada remite al objetivo semanal de la asignatura y a la proximidad del examen para planificar su preparación. | [Cambio de la ficha antes y después](https://github.com/Qpalmer45/IS1-Planificador-de-Estudios/commit/dff440d) |
| 23–24 nov. | Alta de HU48 | Se propuso un ranking privado para comparar horas reales de estudio entre amigos. Al concretar la idea aparecieron tres capacidades distintas: gestionar amistades, registrar tiempo real y calcular la clasificación. La ficha le asignó prioridad baja frente al núcleo académico y dejó pendiente su división antes de comprometerla en un sprint. Al corte del 6 de diciembre seguía como propuesta. | [Issue #55](https://github.com/Qpalmer45/IS1-Planificador-de-Estudios/issues/55) · [Incorporación al catálogo](https://github.com/Qpalmer45/IS1-Planificador-de-Estudios/commit/1c08828) |
| 23–25 nov. | HU45, HU46 y HU47 | Las fichas sitúan la implementación de Sudoku, 2048 y Simon el día 23. El día 25 se añadieron a las fichas los enlaces a sus respectivas issues. Esto distingue la fecha de implementación de la fecha en que quedó documentado el vínculo con el backlog. | [Cambio que enlazó las tres historias](https://github.com/Qpalmer45/IS1-Planificador-de-Estudios/commit/397f01f) |
| 27 nov. | HU28 y HU29 → HU27 | El filtro por estado y la búsqueda por título se incorporaron a la historia de To-Dos rápidos porque operan sobre la misma lista y deben poder usarse a la vez. HU27 pasó de 1 a 3 días estimados para el alcance ampliado. En esa revisión, la gestión y el filtro estaban implementados; la búsqueda y su combinación con el filtro seguían pendientes. | [Cambio de alcance, estimación y criterios](https://github.com/Qpalmer45/IS1-Planificador-de-Estudios/commit/f7ab848) |

### Qué ocurrió con una historia que ya figuraba como terminada

HU27 muestra por qué es importante indicar **qué alcance se aceptó y en qué fecha**. En el Sprint 2 se entregó la lista rápida de To-Dos. El índice del 25 de noviembre todavía recogía HU27 como terminada, con una estimación de un día, y mantenía el filtro y la búsqueda en filas separadas.

El 27 de noviembre se amplió la ficha. Desde entonces, uno de sus criterios exige que, si el usuario busca parte de un título y selecciona «Pendientes», solo aparezcan los To-Dos que cumplan ambas condiciones. La entrega del Sprint 2 sigue siendo válida para el alcance que tenía entonces. Para aceptar la HU27 ampliada queda por demostrar también ese comportamiento combinado.

**Comprobación para el Sprint Final:** crear dos To-Dos que contengan «álgebra» en el título, marcar uno como completado, buscar «álgebra» y seleccionar «Pendientes». Debe aparecer únicamente el pendiente. Al borrar la búsqueda debe mantenerse el filtro de estado y conservarse ambos registros. El resultado de esta comprobación permitirá actualizar la ficha y el índice con el mismo estado.

[Índice del backlog con el corte de noviembre](https://github.com/Qpalmer45/IS1-Planificador-de-Estudios/blob/71afe39/docs/Indice-backlog.md) · [Catálogo de historias al 6 de diciembre](https://github.com/Qpalmer45/IS1-Planificador-de-Estudios/blob/71afe39/docs/Historias-de-usuario.md)