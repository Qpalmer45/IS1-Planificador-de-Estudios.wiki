# Sprint 1: Selección de Tecnologías, Diseño y Definición del Backlog

## 1. Información General del Sprint
* **Proyecto:** IS1 - Planificador de Estudios[cite: 2].
* **Duración:** 1 semana[cite: 2, 4].
* **Metodología:** Scrum con tablero Kanban integrado[cite: 2, 4].
* **Ubicación en documentación:** `docs/wiki/Sprint-1-Seleccion-de-Tecnologias-y-Diseno.md`[cite: 1].

## 2. Objetivo del Sprint (Sprint Goal)
El objetivo del Sprint 1 fue establecer las bases metodológicas, funcionales y tecnológicas del proyecto[cite: 2, 4]:
* Definir las 20 Historias de Usuario (HU) iniciales del Product Backlog y registrarlas como Issues en GitHub[cite: 2].
* Configurar el tablero Kanban en GitHub Projects para gestionar el flujo de trabajo (Workflow)[cite: 2, 4].
* Definir la arquitectura inicial y las tecnologías del proyecto[cite: 1, 2].

## 3. Equipo Scrum y Roles
* **Integrantes del equipo:** Joaquín Palmer Pifarré, Antonio Bucciarelli Imbrondone, Yong Sheng Zhou Zhou, Pablo Pérez Roldán y Andrés Fernández Cordero[cite: 2].
* **Estructura del equipo:** Equipo autoorganizado y multifuncional orientado a la entrega ágil[cite: 4].

## 4. Eventos del Sprint
* **Sprint Planning:** Identificación, redacción, estimación y priorización de las 20 Historias de Usuario iniciales del Product Backlog[cite: 2, 4].
* **Daily Scrum:** Breves reuniones diarias de sincronización de 15 minutos para evaluar el progreso hacia el objetivo del Sprint[cite: 4].
* **Sprint Review:** Demostración del Product Backlog completado y validación de la configuración del tablero de GitHub Projects[cite: 2, 4].
* **Sprint Retrospective:** Análisis del desempeño del equipo, destacando la organización inicial y estableciendo políticas explicitas de trabajo[cite: 4].

## 5. Product Backlog e Historias de Usuario (Issues)
Las Historias de Usuario fueron redactadas utilizando la plantilla estándar: *"Como [rol], quiero [acción], para [beneficio]"*[cite: 3, 4, 5, 6] y estructuradas según los criterios INVEST (Independientes, Negociables, Valiosas, Estimables, Pequeñas y Verificables)[cite: 3, 5].

| ID Issue | Historia de Usuario | Valor / Prioridad | Estimación | Criterios de Aceptación / Estado |
|---|---|---|---|---|
| #1 | **Como** usuario, **quiero** registrarme en la plataforma, **para** tener una cuenta personal[cite: 3, 4, 5, 6]. | Alta | 3 pts | Formulario con validación de datos. (Completado)[cite: 2, 4]. |
| #2 | **Como** usuario, **quiero** iniciar sesión, **para** acceder a mi planificador[cite: 3, 4, 5, 6]. | Alta | 2 pts | Autenticación mediante credenciales correctas. (Completado)[cite: 2, 4]. |
| #3 | **Como** estudiante, **quiero** añadir asignaturas, **para** organizar mis materias[cite: 3, 4, 5, 6]. | Alta | 3 pts | Formulario para ingresar nombre, créditos y color. (Completado)[cite: 2, 4]. |
| #4 | **Como** estudiante, **quiero** definir mi disponibilidad horaria, **para** adaptar el estudio a mi rutina[cite: 3, 4, 5, 6]. | Alta | 5 pts | Configuración de franjas horarias libres por día. (Completado)[cite: 2, 4]. |
| #5 | **Como** estudiante, **quiero** ingresar el horario de clases, **para** evitar solapamientos[cite: 3, 4, 5, 6]. | Alta | 5 pts | Asignación de franjas horarias a asignaturas. (Completado)[cite: 2, 4]. |
| #6 | **Como** estudiante, **quiero** registrar fechas de exámenes, **para** que el sistema los priorice[cite: 3, 4, 5, 6]. | Alta | 3 pts | Introducción de fecha, hora y materia. (Completado)[cite: 2, 4]. |
| #7 | **Como** estudiante, **quiero** añadir entregas y tareas, **para** controlar los plazos[cite: 3, 4, 5, 6]. | Media | 3 pts | Registro con fecha límite e importancia. (Completado)[cite: 2, 4]. |
| #8 | **Como** estudiante, **quiero** un horario generado automáticamente, **para** optimizar mi tiempo[cite: 3, 4, 5, 6]. | Muy Alta | 8 pts | Generación automática de plan de estudio personalizado. (Completado)[cite: 2, 4]. |
| #9 | **Como** estudiante, **quiero** que el plan priorice según urgencia, **para** enfocarme en lo más importante[cite: 3, 4, 5, 6]. | Alta | 5 pts | Priorización según fechas limite e importancia. (Completado)[cite: 2, 4]. |
| #10 | **Como** usuario, **quiero** editar manualmente el horario generado, **para** hacer ajustes cuando sea necesario[cite: 3, 4, 5, 6]. | Media | 5 pts | Reorganización y ajuste de bloques de estudio. (Completado)[cite: 2, 4]. |
| #11 | **Como** usuario, **quiero** ver el calendario en vista semanal y mensual, **para** tener mejor perspectiva[cite: 3, 4, 5, 6]. | Media | 3 pts | Alternancia entre vistas de calendario. (Completado)[cite: 2, 4]. |
| #12 | **Como** usuario, **quiero** recibir notificaciones de estudio, **para** no olvidar mis sesiones[cite: 3, 4, 5, 6]. | Baja | 3 pts | Recordatorios de sesiones programadas. (Completado)[cite: 2, 4]. |
| #13 | **Como** estudiante, **quiero** marcar tareas como completadas, **para** registrar mi avance[cite: 3, 4, 5, 6]. | Media | 2 pts | Indicador visual de estado completado. (Completado)[cite: 2, 4]. |
| #14 | **Como** estudiante, **quiero** recalcular la planificación tras un imprevisto, **para** reajustar mi agenda[cite: 3, 4, 5, 6]. | Alta | 5 pts | Reajuste automático de sesiones de estudio. (Completado)[cite: 2, 4]. |
| #15 | **Como** estudiante, **quiero** configurar descansos entre sesiones, **para** evitar la saturación[cite: 3, 4, 5, 6]. | Baja | 2 pts | Inserción de pausas programadas. (Completado)[cite: 2, 4]. |
| #16 | **Como** usuario, **quiero** ver estadísticas de horas estudiadas, **para** medir mi rendimiento[cite: 3, 4, 5, 6]. | Baja | 3 pts | Métricas e historial de tiempo dedicado. (Completado)[cite: 2, 4]. |
| #17 | **Como** usuario, **quiero** exportar mi plan a PDF/iCal, **para** consultarlo externamente[cite: 3, 4, 5, 6]. | Baja | 3 pts | Exportación de horario en formato descargable. (Completado)[cite: 2, 4]. |
| #18 | **Como** usuario, **quiero** un perfil para gestionar mis datos, **para** mantener actualizada mi cuenta[cite: 3, 4, 5, 6]. | Baja | 2 pts | Edición de datos personales de la cuenta. (Completado)[cite: 2, 4]. |
| #19 | **Como** usuario, **quiero** opción de modo oscuro, **para** adaptar la interfaz a mis preferencias[cite: 3, 4, 5, 6]. | Baja | 1 pt | Selector de tema claro / oscuro. (Completado)[cite: 2, 4]. |
| #20 | **Como** usuario, **quiero** recuperar mi contraseña, **para** volver a acceder si la olvido[cite: 3, 4, 5, 6]. | Media | 3 pts | Proceso de restablecimiento mediante email. (Completado)[cite: 2, 4]. |

## 6. Flujo de Trabajo y Tablero Kanban (Workflow)
Para optimizar el flujo de trabajo, se utilizó un tablero Kanban dentro de GitHub Projects estructurado en las siguientes columnas[cite: 2, 4]: