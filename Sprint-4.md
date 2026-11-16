# Sprint 4 — Gestión académica por asignatura, tareas, recordatorios y planificación horaria

Número del sprint: 4  
Duración: 2 semanas (03/11/2026 - 17/11/2026)  
Estado: Finalizado  

## Objetivo del sprint (Sprint Goal)
Continuar añadiendo funcionalidades a la aplicación, en concreto en relación con la creación de un horario semanal y un calendario, así como completar el apartado de gestión de asignaturas con la gestión individual de cada una de ellas dentro de su pestaña personal (tareas, entregas, temario, recordatorios, dificultad y prioridad).

## Alcance
- Desarrollar la gestión de tareas y entregas asociadas a asignaturas, incluyendo fecha límite y tiempo estimado (HU04).
- Implementar la asignación de nivel de dificultad y prioridad para personalizar la futura distribución del estudio (HU12).
- Incorporar el sistema de recordatorios de próximos eventos, entregas y exámenes en el panel principal (HU19).
- Desarrollar la gestión del temario pendiente dentro del apartado individual de cada asignatura (HU26).
- Diseñar e implementar el horario de clases (HU05)[cite: 26] e iniciar el desarrollo de la vista de calendario semanal (HU07).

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
- **Plan de ejecución:** El equipo divide el trabajo entre las funcionalidades internas del apartado de asignaturas (HU04, HU12, HU19, HU26) y el bloque de planificación temporal (HU05 y HU07), desarrollando tanto la capa de servidor (Flask/SQLite) como la interfaz (HTML/CSS/JS) y sus pruebas unitarias.
- **Seguimiento:** Revisión periódica del avance y resolución de bloqueos mediante reuniones de seguimiento del equipo y actualización del estado de las tarjetas en GitHub Projects.

### Sprint Review
- **Logros alcanzados:** Se logró avanzar de forma sólida e implementar satisfactoriamente tanto las historias centradas en la gestión académica y personalización como la gestión del horario de clases:
  - **HU04 (Gestión de tareas y entregas):** Implementada con creación, edición, borrado, tiempo estimado y validación de fechas límite (incluyendo la corrección de la incidencia #48 para impedir fechas anteriores al día actual).
  - **HU05 (Creación de un horario de clases):** Implementada correctamente en base de datos, backend, interfaz y pruebas unitarias, permitiendo registrar, editar y eliminar las franjas horarias de clases por día sin solapamientos.
  - **HU12 (Dificultad y prioridad de asignaturas):** Implementada en base de datos, API, interfaz de usuario y pruebas unitarias, permitiendo configurar la dificultad y prioridad de asignaturas y tareas.
  - **HU19 (Recordatorios):** Implementada con visualización de próximos eventos y entregas en el panel principal de la aplicación.
  - **HU26 (Gestión del temario por asignatura):** Implementada dentro del espacio individual de cada materia, permitiendo añadir, editar y eliminar temas pendientes.
- **Historias pendientes / no completadas:** Quedó únicamente pendiente de implementación **HU07 (Calendario semanal)**, debido a que el ajuste de última hora para priorizar y cerrar correctamente el horario de clases consumió el margen restante del sprint.
- **Problemas encontrados:** Surgieron dificultades en la organización interna del proyecto, lo que redujo el tiempo efectivo disponible para completar la vista de calendario semanal tras finalizar el horario.
- **Próximos pasos:** Retomar en el siguiente Sprint la historia pendiente **HU07 (Calendario semanal)**, conectarla con el horario de clases ya implementado (**HU05**), la disponibilidad semanal (**HU02**) y el registro de exámenes (**HU03**), y preparar el terreno para el motor de generación automática del plan de estudio (**HU06**).

### Sprint Retrospective

**Puntos que salieron bien**
- **Consolidación del núcleo académico y del horario:** Se completó con éxito todo el bloque funcional asociado a las asignaturas individuales (temario, tareas con entregas, recordatorios, dificultad y prioridad) junto con la creación del horario de clases, dotando a la aplicación de una base sólida para la organización semanal.
- **Mayor madurez técnica y calidad del código:** A diferencia de sprints anteriores, el equipo integró migraciones seguras en SQLite, validaciones robustas en el backend y una batería de pruebas unitarias para respaldar cada nueva funcionalidad.
- **Uso más efectivo de herramientas de apoyo:** Se mejoró la capacidad para guiar y revisar el código generado con asistencia de IA, integrándolo de forma más limpia en la arquitectura existente.

**Problemas encontrados**
- **Dependencia entre bloques funcionales:** El módulo de calendario semanal requería tener cerrada previamente la estructura del horario de clases, lo que retrasó su arranque frente al resto de historias.

**A tener en cuenta para futuros Sprints**
- **Definir responsables claros desde el Sprint Planning:** Asignar desde el primer día paquetes de trabajo desacoplados con hitos intermedios a mitad de sprint para detectar retrasos a tiempo y lograr completar el 100 % del Sprint Backlog.
- **Estandarizar el flujo de trabajo en GitHub:** Mantener ramas pequeñas por historia de usuario, sincronizar `main` con frecuencia y realizar revisiones rápidas mediante Pull Requests.
- **Priorizar el calendario semanal y el motor de planificación:** Centrar los esfuerzos del próximo sprint en completar el calendario semanal (HU07) y las dependencias necesarias para el generador automático de planes de estudio (HU06).