# Sprint 4 — Gestión académica por asignatura, tareas, recordatorios y planificación horaria

Número del sprint: 4  
Duración: 2 semanas (03/11/2026 - 17/11/2026)  
Estado: Finalizado  

## Objetivo del sprint (Sprint Goal)
Continuar añadiendo funcionalidades a la aplicación, en concreto en relación con la creación de un horario semanal y un calendario, así como completar el apartado de gestión de asignaturas con la gestión individual de cada una de ellas dentro de su pestaña personal (tareas, entregas, temario, recordatorios, dificultad y prioridad).

## Alcance
- Desarrollar la gestión de tareas y entregas asociadas a asignaturas, incluyendo fecha límite y tiempo estimado (HU04).
- Implementar la asignación de nivel de dificultad y prioridad para personalizar la futura distribución del estudio (HU12)
- Desarrollar la gestión del temario pendiente dentro del apartado individual de cada asignatura (HU26).
- Iniciar el diseño e implementación del horario de clases (HU05) y la vista de calendario semanal (HU07).

## Sprint Backlog (Historias de Usuario del Sprint)
Se han seleccionado las siguientes 6 Historias de Usuario para desarrollarse en este Sprint:
- HU04 - Gestión de tareas y entregas.
- HU05 - Creación de un horario de clases.
- HU07 - Calendario semanal.
- HU12 - Dificultad y prioridad de asignaturas.
- HU19 - Recordatorios.
- HU26 - Gestión del temario por asignatura.

## Definición de "Terminado" (Definition of Done)
Para considerar completada cualquier Historia de Usuario del Sprint, debe cumplir:
- Código alojado en el repositorio central de GitHub mediante la rama correspondiente e integrado en `main`.
- Persistencia verificada en la base de datos SQLite y endpoints REST operativos sin errores en el navegador.
- Pruebas unitarias automatizadas (`unittest` / tests de interfaz) implementadas y superadas correctamente.
- Revisión de código realizada por al menos otro miembro del equipo antes de su integración final.

## Scrum — evidencias del sprint

### Sprint Planning
- **Sprint Goal:** Completar la gestión académica individual dentro de cada asignatura (tareas, entregas, temario, recordatorios, dificultad y prioridad) e incorporar la creación de horario de clases y calendario semanal.
- **Sprint Backlog completo:** HU04, HU05, HU07, HU12, HU19 y HU26.
- **Plan de ejecución:** El equipo divide el trabajo entre las funcionalidades internas del apartado de asignaturas (HU04, HU12, HU19, HU26) y el bloque de planificación temporal (HU05 y HU07), organizando las tareas en el tablero Kanban de GitHub Projects y desarrollando tanto la capa de servidor (Flask/SQLite) como la interfaz (HTML/CSS/JS) y sus pruebas unitarias.
- **Seguimiento:** Revisión periódica del avance y resolución de bloqueos mediante reuniones de seguimiento del equipo y actualización del estado de las tarjetas en GitHub Projects.

### Sprint Review
- **Logros alcanzados:** Se logró avanzar de forma sólida e implementar satisfactoriamente las historias centradas en la gestión académica y personalización:
  - **HU04 (Gestión de tareas y entregas):** Implementada con creación, edición, borrado, tiempo estimado y validación de fechas límite (incluyendo la corrección de la incidencia #48 para impedir fechas anteriores al día actual).
  - **HU12 (Dificultad y prioridad de asignaturas):** Implementada en base de datos, API, interfaz de usuario y pruebas unitarias, permitiendo configurar la dificultad y prioridad de asignaturas y tareas.
  - **HU19 (Recordatorios):** Implementada con visualización de próximos eventos y entregas en el panel principal de la aplicación.
  - **HU26 (Gestión del temario por asignatura):** Implementada dentro del espacio individual de cada materia, permitiendo añadir, editar y eliminar temas pendientes.
- **Historias pendientes / no completadas:** Quedaron pendientes de implementación **HU05 (Creación de un horario de clases)** y **HU07 (Calendario semanal)**, manteniéndose la pestaña de *Horario y Calendario* marcada como «Próximamente» en la interfaz hasta su desarrollo completo.
- **Problemas encontrados:** Surgieron dificultades en la organización interna del proyecto, la sincronización del trabajo entre los integrantes y la coordinación de ramas en el repositorio, lo que redujo el tiempo efectivo disponible para abordar el módulo de horario y calendario semanal.
- **Próximos pasos:** Retomar en el siguiente Sprint las historias pendientes del bloque horario (**HU05** y **HU07**), conectarlas con la disponibilidad semanal (**HU02**) y el registro de exámenes (**HU03**), y preparar el terreno para el motor de generación automática del plan de estudio (**HU06**).

### Sprint Retrospective

**Puntos que salieron bien**
- **Consolidación del núcleo académico:** Se completó con éxito todo el bloque funcional asociado a las asignaturas individuales (temario, tareas con entregas, recordatorios, dificultad y prioridad), dotando a la aplicación de utilidad real para organizar cada materia.
- **Mayor madurez técnica y calidad del código:** A diferencia de sprints anteriores, el equipo integró migraciones seguras en SQLite, validaciones robustas en el backend y una batería de pruebas unitarias para respaldar cada nueva funcionalidad.
- **Uso más efectivo de herramientas de apoyo:** Se mejoró la capacidad para guiar y revisar el código generado con asistencia de IA, integrándolo de forma más limpia en la arquitectura existente.

**Problemas encontrados**
- **Organización interna del proyecto:** Faltó una división más clara y temprana de responsabilidades entre los módulos independientes (gestión por asignatura frente a calendario/horario), provocando cuellos de botella en la recta final del sprint.
- **Gestión de flujo en Git y sincronización:** Hubo momentos de desfase entre ramas locales y el repositorio remoto que obligaron a dedicar tiempo extra a reorganizar cambios antes de integrarlos.
- **Dependencia entre bloques funcionales:** El módulo de calendario semanal y horario requería una estructura previa más definida, lo que retrasó su arranque frente al resto de historias.

**A tener en cuenta para futuros Sprints**
- **Definir responsables claros desde el Sprint Planning:** Asignar desde el primer día paquetes de trabajo desacoplados con hitos intermedios a mitad de sprint para detectar retrasos a tiempo.
- **Estandarizar el flujo de trabajo en GitHub:** Mantener ramas pequeñas por historia de usuario, sincronizar `main` con frecuencia y realizar revisiones rápidas mediante Pull Requests.
- **Priorizar el bloque de planificación temporal:** Centrar los esfuerzos del próximo sprint en completar el horario de clases (HU05), el calendario semanal (HU07) y las dependencias necesarias para el generador automático (HU06).