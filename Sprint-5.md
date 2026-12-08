# Sprint 5

Número del sprint: 5  
Duración: 2 semanas (17/11/2026 - 01/12/2026)  
Estado: Terminado  

## Objetivo del sprint (Sprint Goal)
El objetivo de este Sprint va a ser continuar con la implementación de historias de usuario, centrándonos en la generación de un plan de estudio ahora que ya están otras funcionalidades que la complementan/apoyan, y acompañándolo con otras historias de usuarios como las diseñadas para la accesibilidad o personalización de la aplicación web.

## Sprint Backlog (Historias de Usuario del Sprint)
 - HU13 - Horas deseadas por asignatura  
 - HU44 - Resolver retos diarios de ajedrez para activar la mente  
 - HU40 - Elegir entre modo claro y oscuro  
 - HU45 - Resolver reto diario de Sudoku  
 - HU06 - Generación automática del plan de estudio  
 - HU46 - Jugar partida de 2048 en descansos  
 - HU47 - Jugar reto de memoria secuencial (Simon)  
 - HU41 - Aprovechar el ancho disponible del panel principal  
 - HU07 - Calendario semanal (pendiente del anterior Sprint)
 - HU16 - Perfil y preferencias de aprendizaje  

## Scrum — evidencias del sprint

### Sprint Planning
El Sprint backlog propuesto anteriormente fue elegido para cumplir el Sprint goal, intentando implementar estas funcionalidad usando TDD trabajando todo el equipo en ellas. Se ha elegido una mayor cantidad de historias de usuario en comparación a otros Sprints, pero estimamos que se podrán realizar todas gracias a la mayor familiaridad con el flujo de trabajo. También aplicaremos de mejor manera la metodología de "commit intensive" intentando subir al repositorio remoto los cambios que hagamos de forma mas frecuente.

### Sprint Review
* **Logros alcanzados:** se consiguieron implementar distintas funcionalidades a la aplicación web a partir de lo planeado al principio del Sprint, incluyendo una que podría verse cómo una de gran importancia (generación de un plan de estudio), y adaptar algunas pasadas para que no hubiese problemas, todo cono sus respectivas pruebas unitarias. También se avanzó en la documentación, sobre todo en la resolución de problemas en las historias de usuario y el RTF propuesto por otro grupo:
  * **Revisión de antiguas HU implementadas:** se corrigieron algunos errores encontrados de algunas funcionalidades implementadas anteriormente para que funcionasen correctamente con las nuevas.
  * **HU06 / HU07 (Generación automática del plan y calendario semanal):** Implementado el selector visual de bloqueos horarios semanales, el reparto automático de horas según objetivos por asignatura, prioridad, dificultad y proximidad de exámenes/entregas, el cálculo de déficits de tiempo y la visualización del plan semanal en el panel de **Inicio** con persistencia en `localStorage` (se guarda tras salir de la aplicación).
  * **HU02 (Disponibilidad semanal):** Sigue pendiente la configuración de franjas recurrentes por día. Los bloqueos de esta versión corresponden a fechas concretas.
  * **HU12 / HU13 (Dificultad, prioridad y horas deseadas por asignatura):** Integración de los objetivos semanales por asignatura (en minutos) como prioridad en el reparto de horas antes de distribuir los huecos sobrantes según dificultad y prioridad.
  * **HU16 (Perfil y preferencias de aprendizaje):** Añadido el selector de avatar con banderas de países/territorios y escudos de ligas de fútbol mediante.
  * **HU19 (Recordatorios):** Incorporada la configuración personalizada de antelación de avisos (0, 1, 3, 7, 14, 30 o 60 días).
  * **HU40 / HU41 (Modo claro/oscuro y diseño del panel principal):** Implementación y estabilización del cambio entre modo claro y modo oscuro en las distintas interfaces pudiendo hacer tanto en el inicio de sesión como en la pagina principal de la aplicación, además de ajustes para aprovechar mejor el ancho del panel principal.
  * **HU44 / HU45 / HU46 / HU47 (Juegos mentales para descansos):** Creación de la pestaña «Juegos mentales» integrando el reto diario de 5 ejercicios de ajedrez (conectado a Chess Puzzle API con 5 puzzles locales de reserva), Sudoku diario determinista con validación en servidor, 2048 y Simon con progreso guardado por usuario.
  * **Calidad, pruebas y auditoría documental (RTF e INVEST):** Realizada la auditoría completa de historias de usuario ('Indice-backlog.md`, `Analisis-INVEST-Historias-de-Usuario.md`), resolución de hallazgos de la Revisión Técnica Formal (RTF), actualización de la documentación técnica (`docs/tecnica/`) y ampliación de la suite automatizada (157 pruebas Jest y 178 pruebas Python). También se hicieron las RTFs a los grupos correspondiente del buscador de sombras y unimovil, y las actas para las revisiones a nuestro grupo.

* **Problemas encontrados:**
  * **Dificultad en la implementación del modo oscuro en algunas interfaces:** Al extender el tema oscuro (`theme.js` y `style.css`) a todas las vistas y componentes dinámicos aparecieron inconsistencias visuales y problemas de contraste en ciertos elementos, lo que obligó a realizar ajustes adicionales en CSS y ampliar las pruebas (`theme.test.js`) en commits posteriores.
  * **Dificultad para decidir la prioridad y distribución de horas en el plan de estudio:** Definir la lógica de reparto en `planificador.py` y `plan.js` resultó complejo al combinar objetivos semanales por asignatura, franjas libres, prioridad, dificultad y proximidad de exámenes/entregas sin generar concentraciones excesivas ni descuadres, requiriendo iterar el algoritmo y reforzar las pruebas (`test_reparto_horas.py`, `test_objetivos_semanales.py`).
  * **Problemas con las Historias de Usuario (definición, *overlap* y dependencias):** Durante la revisión del backlog y la RTF se detectaron historias con definiciones ambiguas, solapamientos funcionales (*overlap*, como HU03 absorbida por HU04, HU08/HU42 absorbidas por HU06/HU07 o HU22/HU24/HU25 absorbidas por HU18) y dependencias cruzadas que vulneraban el criterio *Independent* de INVEST, exigiendo reestructurar y depurar el catálogo.
* **Próximos pasos:** continuar con el desarrollo de la aplicación web, revisar la documentación de la wiki, y solucionar los problemas propuestos en la RTF.

### Sprint Retrospective  
**Puntos que salieron bien**  
Al tener ya la experiencia de anteriores Sprints, en este se pudieron desarrollar bastantes más historias de usuario sin excederse con la planificación inicial ni acabar dejando alguna pendiente. Además, se aplicó correctamente el "commit extensive" en que nos propusimos mejorar en el anterior Sprint, haciendo commits y push al repositorio remoto de forma más frecuente tras cada adición funcional.  
Además, se ha mejorado también en el uso de la documentación tanto en la wiki como en el docs del código y la comunicación dentro del equipo sobre los avance que ha hecho cada uno.  
Finalmente, se han intentado resolver ya los problemas con las historias de usuario que llevábamos arrastrando, lo que hizo que se trabajase con menor confusión o incertidumbre sobre  las HU.

**Problemas encontrados**  
Se han producido problemas sobre todo con las RTF (tanto las redactadas como las recibidas). En su mayoría se han debido a la inexperiencia con ellas, haciendo que no se tuviese una idea clara de cómo debían hacerse o escribirse. Además, la comunicación con otros grupos y encuadre de horarios para hacer las reuniones y actas resultó complicada.

**A tener en cuenta para futuros Sprints**  
Acercándonos ya al final del proyecto, nos queda pulir completamente nuestra metodología de trabajo y revisar que todo lo que tenemos está hecho de manera correcta con ayuda de las RTFs que nos hicieron los demás grupos. 