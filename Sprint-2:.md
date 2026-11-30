# Sprint 2 — Selección de tecnologías y diseño inicial

Número del sprint: 2  
Duración: 2 semanas (02/10/2026 - 20/10/2026)  
Estado: Finalizado  

## Objetivo del sprint (Sprint Goal)
Seleccionar la pila tecnológica de la aplicación e implementar/diseñar la estructura base y las funcionalidades de registro, inicio de sesión, lista de To-Dos, gestión de asignaturas y apartado individual por asignatura. 

## Alcance
- Seleccionar tecnologías básicas para una aplicación web y dejar documentadas las decisiones pendientes.
- Diseñar y desarrollar el flujo de registro e inicio de sesión de usuarios.
- Implementar la gestión básica de asignaturas y la vista individual detallada por materia.
- Diseñar y desarrollar la lista de To-Dos rápida.
- Registrar acuerdos del equipo, análisis de riesgos, decisiones de arquitectura y tareas pendientes.

## Sprint Backlog (Historias de Usuario del Sprint)
Las 5 Historias de Usuario seleccionadas y asumidas por el equipo para este Sprint son:
- HU01 - Gestión de asignaturas.
- HU20 - Registro de usuario.
- HU21 - Inicio de sesión.
- HU23 - Apartado individual por asignatura.
- HU27 - Lista de To-Dos rápida.

## Tecnologías elegidas por el equipo
La aplicación será web. Por decisión actual del equipo, se utilizarán Python, HTML, CSS y JavaScript, y SQLite como base de datos. Se elige Flask como framework ligero de servidor Python. No se han elegido otras dependencias adicionales.

| Tecnología | Función en el planificador |
|---|---|
| Python | Lógica de negocio, tareas, asignaturas y algoritmo de planificación |
| Flask | Servidor web Python: define rutas HTTP y recibe/responde a las peticiones de JavaScript |
| HTML | Estructura de las pantallas y formularios |
| CSS | Estilos y presentación visual |
| JavaScript | Interacciones de usuario y comunicación con el servidor cuando se implemente |
| SQLite | Almacenamiento persistente de usuarios, asignaturas, exámenes, tareas y horarios; Python puede acceder mediante el módulo estándar sqlite3 |

### Aspectos técnicos pendientes
La comunicación entre JavaScript y Python se implementará mediante peticiones HTTP asíncronas utilizando la API fetch() con mensajes en formato JSON.

## Definición de "Terminado" (Definition of Done)
Para considerar completada cualquier Historia de Usuario del Sprint, debe cumplir:
- Código alojado en el repositorio central de GitHub mediante la rama correspondiente.
- Interfaz web funcional y probada localmente sin errores en el navegador.
- Revisión de código realizada por al menos otro miembro del equipo mediante un Pull Request.

## Scrum — evidencias del sprint

### Sprint Planning
- Sprint Goal: Seleccionar tecnologías, definir la arquitectura base y diseñar/desarrollar registro, inicio de sesión, To-Dos, gestión de asignaturas y apartado individual por asignatura.
- Sprint Backlog completo: HU01, HU20, HU21, HU23 y HU27.
- Capacidad estimada: 6 días de trabajo distribuidos entre los 5 integrantes del equipo.
- Plan de ejecución: El equipo se autoorganiza dividiendo las historias en tareas de interfaz (HTML/CSS/JS) y API backend (Flask/Python) asignadas en el tablero Kanban.
- Seguimiento: Inspección diaria en los Daily Scrums de 15 minutos mediante el seguimiento de las tarjetas en el tablero de GitHub Projects.

### Sprint Review

**Referencia de cierre reconstruida.** El historial de `main` al 20/10/2026 corresponde al commit [`a61cbc3`](https://github.com/Qpalmer45/IS1-Planificador-de-Estudios/commit/a61cbc3).

* **Logros alcanzados:** se completaron las historias de usuario HU20(registro), HU21(inicio de sesión) y HU27(lista de to-dos) mientras que la HU23(apartado por asignatura) y la HU01(gestión de asignaturas) siguen en progreso, teniendo ya su pestaña dentro de la aplicación web. 
* **Problemas encontrados:** se han elegido tecnologías y la dinámica de frontend y backend con las que no tenía experiencia ningún participante del equipo, por lo que el desarrollo inicial de la aplicación junto con su servidor y base de datos fue costoso y acabó necesitando la ayuda de la inteligencia artificial generativa. Por ello se acabó infraestimando el tiempo requerido para realizar cada una de las historias de usuario.
* **Próximos pasos:** se quieren seguir implementando más funcionalidades en forma de historias de usuario y refinar el código ya hecho una vez se tenga mejor entendimiento de este y de las tecnologías empleadas.

**Demostración de cómo se ve el proyecto tras este Sprint**  
- Inicio de sesión:  
<img width="768" height="786" alt="login" src="https://github.com/user-attachments/assets/5b9a2ae2-3fd5-4683-9e6c-2be7d10643f9" />  

- Menú principal:  
<img width="768" height="500" alt="home" src="https://github.com/user-attachments/assets/68189f7b-7ee4-45e0-9e50-6cfb5854b61b" />  

- Lista de to-dos:  
<img width="768" height="500" alt="to do" src="https://github.com/user-attachments/assets/234da83d-5e24-4425-924a-1e649a41ae6f" />  

### Sprint Retrospective

**Puntos que salieron bien**  
-Puesta en marcha y superación del arranque: A pesar de las dudas y dificultades iniciales sobre cómo organizar el trabajo en equipo, se logró romper la inercia inicial y poner en marcha el proyecto.  
-Adquisición de conocimientos básicos: El equipo comenzó a adquirir aprendizaje sobre nuevos lenguajes de programación y sobre la metodología de organización y documentación de sprints.   
-Conexión de componentes: Se logró completar la integración funcional entre las capas de front-end y back-end.  

**Problemas encontrados**  
-Dificultades con la Inteligencia Artificial: Hubo falta de experiencia previa trabajando con herramientas de IA, lo que derivó en problemas para entender y controlar el código generado por estas.   
-Cálculo de tiempos erróneo: Faltó criterio para juzgar el tiempo real que requería cada historia de usuario, derivando en una sobreestimación de la capacidad de trabajo que tenía el equipo.   
-Deficiencias en la coordinación: La falta de coordinación y comunicación fluida entre los miembros del equipo dificultó el avance conjunto.   

**A tener en cuenta para futuros Sprints**  
-Ajuste de la planificación: Evitar la sobreambición y ajustar las estimaciones a la capacidad real del equipo en cada sprint.  
-Cohesión de grupo: Fomentar el trabajo en equipo y mejorar la comunicación continua entre los integrantes.   
-Dominio técnico e IA: Incrementar la familiarización con los nuevos lenguajes de programación y mejorar la comprensión crítica del código generado por IA antes de integrarlo.   