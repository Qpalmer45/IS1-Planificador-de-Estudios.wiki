 Documento de Gestión de Riesgos: Proyecto "Planificador de Estudios"
**Asignatura:** Ingeniería del Software I (IS1) - UCM
**Metodología:** Scrum (Sprints de 2 semanas)

---

## 1. Introducción
El presente documento define la **estrategia proactiva** de gestión de riesgos para el proyecto "Planificador de Estudios". Basándonos en las directrices de Boehm y la taxonomía del SEI, el objetivo es evitar desastres en el desarrollo mediante la identificación, análisis, priorización y control de los riesgos antes de que los trabajos técnicos estén demasiado avanzados. 

Dado que el proyecto utiliza Scrum, la monitorización de estos riesgos se integrará de forma natural en los eventos propios del marco de trabajo (Sprint Planning, Daily Scrum y Sprint Retrospective).

---

## 2. Identificación del Riesgo
Se han identificado los siguientes elementos de riesgo específicos que podrían comprometer el éxito del proyecto. Se han clasificado según su naturaleza (Proyecto, Técnicos, Negocio/Académico):

### Riesgos del Proyecto
*   **[R1] Subestimación del tiempo de desarrollo:** Al tener Sprints de solo 1 semana, es altamente probable que las historias de usuario de la generación automática de horarios no quepan en un solo iteración.
*   **[R2] Falta de disponibilidad del equipo:** Bajas por enfermedad o solapamiento con épocas de exámenes parciales en la UCM, reduciendo la capacidad del equipo (5 personas).
*   **[R3] Conflictos de control de versiones:** Pérdida de trabajo o retrasos severos debido a una mala gestión de ramas y *merges* en GitHub por falta de coordinación.

### Riesgos Técnicos
*   **[R4] Inexperiencia con el stack tecnológico / Cambio de tecnologías:** El proyecto inicialmente proponía React/Node.js, pero se ha migrado hacia Flask, Python y SQLite. La falta de fluidez del equipo con este nuevo entorno puede generar código ineficiente o retrasos.
*   **[R5] Complejidad del algoritmo de priorización:** El algoritmo que debe calcular los horarios de estudio automáticos teniendo en cuenta clases, entregas y disponibilidad puede ser más difícil de construir y verificar de lo esperado.
*   **[R6] Integración inestable:** Dificultades al conectar de manera fluida el frontend (HTML/CSS/JS) con el backend (Flask) y la persistencia de datos (SQLite).
*   **[R7] Corriente continua de cambios en requisitos:** Ajustes continuos en la definición de qué debe tener el planificador por falta de claridad inicial o por cambios indicados por la docencia.
*   **[R8] Rendimiento de la aplicación:** La base de datos no es capaz de procesar la recarga del calendario semanal con suficiente velocidad si el usuario realiza múltiples modificaciones seguidas.

### Riesgos de Negocio (Contexto Académico)
*   **[R9] Producto no acorde a la rúbrica (Riesgo de estrategia):** Entregar un producto que funciona, pero que no cumple con los criterios obligatorios de evaluación de la asignatura de Ingeniería del Software I.
*   **[R10] Abandono de un miembro clave:** Que uno de los estudiantes del grupo abandone la asignatura y, por tanto, el proyecto, descompensando el esfuerzo del resto.

---

## 3. Análisis del Riesgo
Se ha estimado la probabilidad de que el riesgo se haga real y la gravedad de sus consecuencias (impacto en tiempo, nota o funcionalidad) utilizando la matriz y los niveles de riesgo de SQAS-SEI.

| ID | Riesgo | Probabilidad | Gravedad (Consecuencia) | Nivel de Riesgo |
|:---|:---|:---|:---|:---:|
| **R5** | Complejidad del algoritmo | Probable | Crítico | **IN** (Intolerable) |
| **R1** | Subestimación de tiempos (Sprints cortos) | Frecuente | Serio | **H** (Alto) |
| **R4** | Cambio a Flask / Inexperiencia técnica | Probable | Serio | **H** (Alto) |
| **R9** | Producto no acorde a rúbrica de evaluación | Remoto | Catastrófico | **H** (Alto) |
| **R10**| Abandono de miembro del equipo | Ocasional | Crítico | **H** (Alto) |
| **R7** | Cambios continuos en requisitos | Ocasional | Serio | **M** (Medio) |
| **R2** | Falta disponibilidad por exámenes | Probable | Menor | **L** (Bajo) |
| **R6** | Dificultades integración Front/Back | Ocasional | Menor | **L** (Bajo) |
| **R3** | Conflictos en GitHub | Ocasional | Menor | **L** (Bajo) |
| **R8** | Bajo rendimiento del calendario | Remoto | Insignificante | **T** (Tolerable) |

*(Leyenda de Probabilidad: Frecuente, Probable, Ocasional, Remoto, Improbable. Gravedad: Catastrófico, Crítico, Serio, Menor, Insignificante).*

---

## 4. Priorización del Riesgo
Aplicando el **Principio de Pareto (Regla 80-20)**, deducimos que el 80% del peligro real para el proyecto se concentra en los riesgos de mayor nivel de exposición. Trazamos una línea de corte por debajo del nivel **H (Alto)**, descartando los riesgos Medios, Bajos y Tolerables para la gestión activa y profunda (aunque se monitorizarán).

**Lista priorizada de riesgos a gestionar (Top 5):**
1. **[R5]** Complejidad del algoritmo de priorización (Nivel IN).
2. **[R1]** Subestimación de tiempos en Sprints (Nivel H).
3. **[R4]** Inexperiencia técnica por cambio a Flask (Nivel H).
4. **[R10]** Abandono de un miembro del equipo (Nivel H).
5. **[R9]** Producto no acorde a la rúbrica (Nivel H).

---

## 5. Plan de Reducción, Supervisión y Gestión del Riesgo (RSGR)
A continuación, se detalla el plan de acción táctico para los 3 riesgos técnicos y de proyecto más graves (Top 3) detectados. Se ha optado por una estrategia de **Control/Mitigación**.

### 3.1 Riesgo 1: [R5] Complejidad del algoritmo de priorización (IN)
*   **3.1.1 Reducción:** Prototipado iterativo. Se comenzará en el Sprint 2 con un algoritmo "ficticio" o de reglas extremadamente simples. Solo se añadirá complejidad matemática en los últimos sprints cuando la base de la app esté estable. Aplicación de desarrollo incremental extremo.
*   **3.1.2 Supervisión:** El *Product Owner* verificará en cada *Sprint Review* si los resultados arrojados por el algoritmo son válidos. En la *Daily Scrum* se preguntará explícitamente si hay bloqueos en esta lógica.
*   **3.1.3 Gestión (Contingencia):** Si para el penúltimo Sprint el algoritmo sigue sin funcionar correctamente, se "asumirá y degradará" el riesgo: el sistema pasará a permitir únicamente que el usuario asigne sus horas manualmente en bloques predefinidos, eliminando la automatización pero asegurando un producto entregable y funcional.

### 3.2 Riesgo 2: [R1] Subestimación de tiempos en Sprints cortos (H)
*   **3.2.1 Reducción:** *Fregado de requisitos*. Aplicación estricta del concepto de Producto Mínimo Viable (MVP). Las Historias de Usuario (ej. *Como estudiante, quiero ingresar mis clases...*) se dividirán en subtareas de máximo 1-2 días de esfuerzo.
*   **3.2.2 Supervisión:** Monitoreo activo del trabajo en curso usando el tablero de GitHub Projects (Kanban integrado). El Scrum Master velará por limitar el *Work In Progress (WIP)* para evitar cuellos de botella diarios.
*   **3.2.3 Gestión (Contingencia):** Si al cierre del Sprint 3 se constata que la velocidad del equipo es muy inferior a la estimada, el *Product Owner* reordenará y eliminará Historias de Usuario del *Product Backlog* que aporten menor valor, negociando el alcance final.

### 3.3 Riesgo 3: [R4] Inexperiencia técnica con Flask/Python (H)
*   **3.3.1 Reducción:** Sesiones de "Programación en pareja" (Pair Programming, técnica extrema) entre el miembro con más conocimientos de Python y los que tengan menos. Inversión del Sprint 1 para realizar tutoriales y un "Hello World" con Base de Datos en lugar de desarrollar *features* complejas.
*   **3.3.2 Supervisión:** En las revisiones de código previas a aprobar *Pull Requests* en GitHub. El Scrum Master verificará en las *Sprint Retrospectives* el nivel de confort del equipo con las herramientas.
*   **3.3.3 Gestión (Contingencia):** Si Flask resulta inabarcable en el marco de tiempo, se transferirá el riesgo simplificando la arquitectura técnica: se eliminará el backend complejo y se utilizará *LocalStorage* en el navegador o un backend genérico "BaaS" muy básico solo para poder pasar la evaluación.

---

## 6. Monitorización de Riesgos dentro del Marco Scrum
Para asegurar que este documento no quede en el olvido, la monitorización continua se insertará en las ceremonias ágiles:

*   **Sprint Planning:** Antes de comprometer el *Sprint Backlog*, el equipo revisará brevemente la tabla Top 5 de riesgos para asegurar que no se están asumiendo tareas que detonen de golpe los riesgos IN o H.
*   **Daily Scrum:** Se utilizará el enfoque basado en flujo. Ante las preguntas habituales, si un miembro menciona un bloqueo prolongado (ej. *estoy atascado con SQLAlchemy*), el *Scrum Master* identificará inmediatamente que se está materializando el **[R4]**, aplicandoPair Programming en ese momento.
*   **Sprint Retrospective:** Se reservarán los últimos 10 minutos para evaluar si la probabilidad o las consecuencias de los riesgos documentados han subido o bajado. Si se detectan nuevos, se actualizará el Plan RSGR.
