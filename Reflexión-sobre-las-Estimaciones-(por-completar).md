## 1. Introducción
Durante el desarrollo del Planificador de Estudios se han realizado estimaciones de esfuerzo para las historias de usuario seleccionadas en cada Sprint.

El objetivo de este documento es analizar la adecuación de dichas estimaciones, identificar las causas de las desviaciones y evaluar cómo ha evolucionado la capacidad de planificación del equipo.

Las estimaciones se expresan en días de esfuerzo y no necesariamente en días naturales, puesto que varias tareas pueden desarrollarse simultáneamente.

No se dispone de un registro exhaustivo de las horas efectivamente dedicadas a cada tarea, por lo que la evaluación se basa principalmente en el cumplimiento de los objetivos de cada Sprint y las dificultades recogidas en las retrospectivas.
## 2. Sprint 1: Planificación inicial

Durante el primer Sprint, el equipo centró sus esfuerzos en la definición del producto, la elaboración de historias de usuario y la preparación del entorno de trabajo.

No se estableció un Sprint Backlog de funcionalidades, dado que el objetivo principal era sentar las bases del proyecto.

Aunque se alcanzaron los objetivos previstos, parte del trabajo se concentró en la segunda mitad del Sprint. La falta de experiencia con Scrum y GitHub dificultó la distribución temporal de las tareas.

**Lección aprendida:** Es necesario distribuir el trabajo desde el inicio del Sprint y considerar el tiempo de aprendizaje de las herramientas dentro de la planificación.
## 3. Sprint 2: Primeras funcionalidades

Se seleccionaron cinco historias de usuario:

- HU01: Gestión de asignaturas.
- HU20: Registro de usuario.
- HU21: Inicio de sesión.
- HU23: Apartado individual por asignatura.
- HU27: Lista de To-Dos.

Al finalizar el Sprint se completaron tres de las cinco historias seleccionadas, quedando HU01 y HU23 pendientes.

El porcentaje de cumplimiento fue del 60 %.

La principal causa de la desviación fue la falta de experiencia con las tecnologías seleccionadas y la complejidad de integrar el frontend, el backend y la base de datos.

**Lección aprendida:** Las estimaciones deben contemplar el aprendizaje tecnológico, la integración de componentes y la resolución de errores, y no únicamente el desarrollo de las funcionalidades.
## 4. Sprint 3: Adaptación de la planificación

Tras las desviaciones del Sprint anterior, se decidió reducir el número de historias de usuario seleccionadas.

Se planificó finalizar HU01 y HU23, además de incorporar pruebas unitarias de frontend y backend y mejorar la documentación.

Las dos historias fueron completadas, alcanzándose un cumplimiento funcional del 100 %.

La incorporación de pruebas unitarias supuso una carga adicional, pero la reducción del alcance permitió completar los objetivos previstos. También se tuvo en cuenta la menor disponibilidad del equipo debido a los exámenes universitarios.

**Lección aprendida:** Una planificación conservadora y ajustada a la capacidad real del equipo permite obtener incrementos de mayor calidad y reducir el trabajo pendiente.
## 5. Sprint 4: Dependencias y complejidad técnica

Se seleccionaron seis historias de usuario, con una estimación orientativa conjunta de nueve días de esfuerzo.

Al finalizar el Sprint se habían completado cinco de las seis historias previstas, quedando HU07, relativa al calendario semanal, pendiente para el siguiente Sprint.

El porcentaje de cumplimiento fue del 83,33 %.

La principal desviación estuvo relacionada con la complejidad del horario de clases y las dependencias entre distintas funcionalidades.

La estimación individual de una historia de usuario no reflejaba completamente el impacto de las tareas de integración con otros componentes.

**Lección aprendida:** Es necesario identificar las dependencias antes de realizar las estimaciones y establecer un orden de ejecución que reduzca los bloqueos entre tareas.
## 6. Sprint 5: Consolidación de las estimaciones

En este Sprint se seleccionaron diez historias de usuario, con una estimación orientativa conjunta de quince días de esfuerzo.

El incremento del número de historias seleccionadas fue posible gracias a la mayor familiaridad del equipo con las tecnologías y la metodología de trabajo.

Según la Sprint Review, se alcanzaron los objetivos funcionales previstos, incluyendo la generación automática del plan de estudio y el calendario semanal pendiente del Sprint anterior.

No obstante, la complejidad del algoritmo de planificación, las correcciones de errores y las tareas derivadas de las Revisiones Técnicas Formales añadieron trabajo adicional.

**Lección aprendida:** La experiencia adquirida mejora la capacidad de estimación, pero sigue siendo necesario reservar margen para integración, pruebas, revisiones y posibles imprevistos.
## 7. Comparativa de resultados

| Sprint | HU seleccionadas | HU completadas según la Review | HU pendientes | Cumplimiento |
|---|---:|---:|---:|---:|
| Sprint 1 | No aplicable | No aplicable | No aplicable | No aplicable |
| Sprint 2 | 5 | 3 | 2 | 60 % |
| Sprint 3 | 2 | 2 | 0 | 100 % |
| Sprint 4 | 6 | 5 | 1 | 83,33 % |
| Sprint 5 | 10 | 10 | 0 | 100 % |

El porcentaje de cumplimiento se calcula dividiendo el número de historias completadas según la Sprint Review entre las historias seleccionadas inicialmente.

Estos porcentajes representan el cumplimiento del alcance planificado y no la precisión temporal de las estimaciones.

Las historias trasladadas de un Sprint a otro se contabilizan como compromisos de cada Sprint, pero no como dos funcionalidades diferentes del producto.

Se observa una mejora general respecto al Sprint 2, aunque el Sprint 4 evidencia que las dependencias técnicas todavía pueden producir desviaciones.

Los resultados del Sprint 5 deben contrastarse con los criterios de aceptación y el estado de las Issues para confirmar el cierre definitivo de cada historia.

## 8. Conclusiones y medidas de mejora

La experiencia adquirida durante el proyecto ha permitido mejorar progresivamente la capacidad del equipo para estimar y distribuir el trabajo.

Las principales causas de desviación identificadas han sido:

- Falta de experiencia tecnológica.
- Subestimación de la complejidad de las funcionalidades.
- Dependencias entre historias de usuario.
- Disponibilidad variable por obligaciones académicas.
- Trabajo adicional derivado de las pruebas y las RTF.
- Necesidad de corregir errores de funcionalidades anteriores.

Para mejorar las estimaciones en futuros proyectos, se proponen las siguientes medidas:

1. Descomponer las historias de usuario complejas en tareas más pequeñas.
2. Estimar conjuntamente las tareas durante el Sprint Planning.
3. Tener en cuenta la disponibilidad real de cada integrante.
4. Identificar las dependencias antes de seleccionar el Sprint Backlog.
5. Reservar margen para pruebas, integración y correcciones.
6. Registrar el esfuerzo real dedicado a cada tarea.
7. Comparar las estimaciones con los resultados al finalizar cada Sprint.
8. Utilizar las retrospectivas para ajustar las estimaciones futuras.

La principal conclusión es que una buena estimación no consiste únicamente en calcular el tiempo de desarrollo, sino en considerar todos los factores que intervienen en la entrega de un incremento de software de calidad.
