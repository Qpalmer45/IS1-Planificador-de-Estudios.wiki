# Sprint 1 — Selección de tecnologías y diseño inicial

Número del sprint: 1  
Duración: 1 semana  
Estado: En curso  

## Objetivo del sprint
Seleccionar la pila tecnológica de la aplicación e implementar/diseñar la estructura base y las funcionalidades de registro, inicio de sesión, lista de To-Dos, gestión de asignaturas y apartado individual por asignatura. El objetivo es obtener decisiones técnicas, la base del proyecto y diseños revisables, sin presuponer que todas las funcionalidades estén totalmente finalizadas.

## Alcance
- Seleccionar tecnologías básicas para una aplicación web y dejar documentadas las decisiones pendientes.
- Diseñar y desarrollar el flujo de registro e inicio de sesión de usuarios.
- Implementar la gestión básica de asignaturas y la vista individual detallada por materia.
- Diseñar una lista de To-Dos convencional.
- Registrar acuerdos, riesgos y tareas pendientes.

## Sprint Backlog (Historias de Usuario del Sprint)
Las 5 Historias de Usuario seleccionadas y asumidas por el equipo para este Sprint son:
- HU01 - Gestión de asignaturas.
- HU20 - Registro.
- HU21 - Inicio de sesión.
- HU23 - Apartado individual por asignatura.
- HU27 - Lista de To-Dos rápida.

## Tecnologías elegidas por el equipo
La aplicación será **web**. Por decisión actual del equipo, se utilizarán **Python, HTML, CSS y JavaScript**, y **SQLite** como base de datos. Se elige **Flask** como framework ligero de servidor Python. No se han elegido otras dependencias adicionales.

| Tecnología | Función en el planificador |
|---|---|
| Python | Lógica de negocio, tareas, asignaturas y algoritmo de planificación |
| Flask | Servidor web Python: define rutas HTTP y recibe/responde a las peticiones de JavaScript |
| HTML | Estructura de las pantallas y formularios |
| CSS | Estilos y presentación visual |
| JavaScript | Interacciones de usuario y comunicación con el servidor cuando se implemente |
| SQLite | Almacenamiento persistente de usuarios, asignaturas, exámenes, tareas y horarios; Python puede acceder mediante el módulo estándar sqlite3 |



### Aspectos técnicos pendientes
La comunicación entre JavaScript y Python se implementará mediante **fetch y peticiones HTTP con JSON**, aun tenemos que averiguar bien como funciona.



## Scrum — evidencias del sprint
### Sprint Planning
- Sprint Goal: Seleccionar tecnologías, definir la arquitectura base y diseñar/desarrollar registro, inicio de sesión, To-Dos, gestión de asignaturas y apartado individual por asignatura.
- Sprint Backlog completo: HU01, HU20, HU21, HU23 y HU28.
- Capacidad estimada: 6 días de trabajo distribuidos entre los 5 integrantes del equipo.

### Sprint Review
Mostrar comparación de tecnologías, decisión aprobada (si existe) y diseños/wireframes de las tres funcionalidades. Recoger feedback y cambios del Product Backlog.

### Sprint Retrospective
Registrar qué funcionó, qué no funcionó y 1–3 acciones de mejora con responsables. Completar después de celebrarla.


## Estado y siguiente sprint
**Documentado:** objetivo, alcance y propuestas de diseño y tecnologías.
**Por verificar:** decisiones finales del equipo, diseños reales, fechas, responsables, reuniones y evidencias.
**Siguiente paso propuesto:** aprobar decisiones y diseños antes de implementar.

