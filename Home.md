# Planificador de Estudios · Ingeniería del Software I

Proyecto del Grupo 6 del Doble Grado en Matemáticas e Ingeniería Informática de la UCM. La aplicación permite organizar asignaturas, clases, tareas y exámenes y generar un plan semanal de estudio a partir del tiempo disponible.

## Evolución del proyecto por sprint

| Sprint | Fechas | Duración natural | Qué se trabajó |
|---|---|---:|---|
| [Sprint 1](Sprint-1) | 18 sep. – 2 oct. | 14 días | Definición del producto, primeras historias de usuario y organización del trabajo en GitHub. |
| [Sprint 2](Sprint-2) | 2 – 20 oct. | 18 días | Elección de Flask y SQLite. La revisión recoge el registro, el inicio de sesión y la lista rápida de tareas. La gestión de asignaturas continuó en el siguiente sprint. |
| [Sprint 3](Sprint-3) | 20 oct. – 3 nov. | 14 días | Desarrollo de la gestión de asignaturas y sus apartados individuales. Incorporación de pruebas para comprobar funcionalidades de este sprint y de los anteriores. |
| [Sprint 4](Sprint-4) | 3 – 17 nov. | 14 días | Gestión de tareas, entregas, horarios y recordatorios. Incorporación de la dificultad y la prioridad de las asignaturas como datos para la planificación. |
| [Sprint 5](Sprint-5) | 17 nov. – 1 dic. | 14 días | Generación del plan semanal, reparto de horas y revisión de las historias de usuario a partir de las RTF. |
| [Sprint Final · guía de trabajo](https://github.com/Qpalmer45/IS1-Planificador-de-Estudios/blob/main/docs/Guia_Sprint_Final_IS1.pdf) | Hasta el 15 dic. | — | Objetivos previstos: verificar las correcciones de las RTF, publicar la aplicación web y preparar la memoria de entrega. |

Los [backlogs de cada sprint](https://github.com/Qpalmer45/IS1-Planificador-de-Estudios/tree/main/docs/sprint-backlogs) permiten comparar el trabajo seleccionado con el resultado que recoge cada revisión.

## Historias de usuario y decisiones de gestión

| Para consultar… | Documento |
|---|---|
| La correspondencia entre cada HU, su *issue*, sus dependencias y el estado registrado en el último corte del índice | [Índice del Product Backlog](https://github.com/Qpalmer45/IS1-Planificador-de-Estudios/blob/main/docs/Indice-backlog.md) |
| El alcance, la estimación y los criterios de aceptación de una historia | [Catálogo de historias de usuario](https://github.com/Qpalmer45/IS1-Planificador-de-Estudios/blob/main/docs/entrega-final/Historias-de-usuario.md) |
| Por qué se revisaron historias solapadas o dependientes | [Análisis INVEST](https://github.com/Qpalmer45/IS1-Planificador-de-Estudios/blob/main/docs/Analisis-INVEST-Historias-de-Usuario.md) |
| Qué riesgos se identificaron y cómo evolucionaron durante los sprints | [Gestión del riesgo](Gestión-del-riesgo) |
| Qué aprendió el equipo al estimar en días y cómo plantearía nuevas estimaciones | [Reflexión sobre la estimación](Reflexión-Estimacion) |

## Aplicación y pruebas

- [Arquitectura y diseño](https://github.com/Qpalmer45/IS1-Planificador-de-Estudios/blob/main/docs/tecnica/02-Arquitectura-y-diseno.md) · Componentes de la aplicación y relación entre interfaz, servidor y base de datos.
- [Manual de instalación y uso](https://github.com/Qpalmer45/IS1-Planificador-de-Estudios/blob/main/docs/tecnica/05-Manual-instalacion-y-uso.md) · Pasos para ejecutar el proyecto en local.
- [Plan de pruebas y resultados](https://github.com/Qpalmer45/IS1-Planificador-de-Estudios/blob/main/tests/README.md) · Comandos de Python y Jest, casos de referencia, aislamiento de SQLite y alcance de las mediciones de cobertura.

## Revisiones técnicas formales recibidas

| Revisión | Observaciones y respuesta del equipo | Seguimiento |
|---|---|---|
| Grupo 4 · 19 hallazgos | [Informe recibido](https://github.com/Qpalmer45/IS1-Planificador-de-Estudios/blob/main/docs/Informe-RTF-Planificador-de-Estudios.pdf) · [Acta de la reunión](https://github.com/Qpalmer45/IS1-Planificador-de-Estudios/blob/main/docs/Acta_RTF_Planificador_de_Estudios_Grupo-4.md) | [Guía de resolución por hallazgo](https://github.com/Qpalmer45/IS1-Planificador-de-Estudios/blob/main/docs/Guia-resolucion-RTF.md) |
| Grupo 5 · 31 observaciones | [Acta con las observaciones numeradas y la respuesta del equipo](https://github.com/Qpalmer45/IS1-Planificador-de-Estudios/blob/main/docs/Acta_RTF_Planificador_de_Estudios_Grupo-5.md) | [Guía de correcciones y comprobaciones](https://github.com/Qpalmer45/IS1-Planificador-de-Estudios/blob/main/docs/Guia-correcciones-RTF-Planificador_Grupo-5.md) |
