# Sprint 3 — Pruebas unitarias y nuevas funcionalidades  
Número del sprint: 3  
Duración: 2 semanas (20/10/2026 - 03/11/2026)  
Estado: Terminado  

## Objetivo del sprint (Sprint Goal)
Codificar pruebas unitarias para el código ya hecho en anteriores Sprints y estar seguros de que se pasan estos tests, además de comentarlo para mejor entendimiento y trabajo con este. En caso de encontrar errores con estos tests, modificar el código para que se pasen. También arreglar y completar partes de la documentación según el feedback dado en clase y continuar con el desarrollo de la aplicación web implementando más historias de usuario (HU01 y HU23 sobre la gestión de asignaturas).

## Sprint Plannning
 - Sprint Goal: las metas mencionadas en el anterior apartado.
 - Sprint backlog completo: HU01, HU23, test unitarios.
 - Plan de ejecución: se intentarán corregir los errores anteriores lo antes posible para poder trabajar correctamente en el desarrollo de nuevo código. Las nuevas historias de usuario a desarrollar se harán con el método de Test Driven Development, usando test unitarios que también se harán para el código ya hecho, repartiendo esta responsabilidad entre todos los integrantes del grupo.
 - Seguimiento: se seguirá usando el seguimiento de las tarjetas en el tablero de GitHub Projects para ver la progresión del trabajo y Daily Scrums cuando sea posible ya sea en persona (en clase) o brevemente por chat grupal. 

### Sprint Backlog propuesto
Las 2 Historias de Usuario seleccionadas y asumidas por el equipo para este Sprint son:
- HU01 - Gestión de asignaturas.
- HU23 - Apartado individual por funcionalidad.  
Además, fuera de las historias de usuario, la creación de pruebas unitarias tanto para el frontend como para el backend.

## Sprint Review
* **Logros alcanzados:** se completaron tanto las historias de usuarios escogidas para el Sprint Backlog (HU01 y HU23) como las pruebas unitarias para front y backend. También se completó la documentación de los anteriores Sprint que hacía falta mejorar (el Sprint review y Sprint retrospective) y se comentó exhaustivamente cada parte de código para su mejor entendimiento entre en equipo, facilidad de saber la funcionalidad de cada parte en caso de error o querer hacer cambios, y mejor uso de la IA para ayudar a desarrollar el proyecto.  
* **Problemas encontrados:** primera vez trabajando con pruebas unitarias, lo que requirió investigación sobre cómo realizarlos y aplicarlos en nuestro código. La gran cantidad de estas pruebas hizo que no se pudiera avanzar demasiado en el desarrollo de más funcionalidades para la aplicación, y aunque esto se tuvo en cuenta durante el Sprint planning para elegir un Sprint backlog reducido, resultará en comenzar a trabajar en funcionalidades que creemos esenciales como el manejo de horarios en Sprints futuros.  
* **Próximos pasos:** como se dijo en el anterior apartado, se quiere empezar ya a implementar funcionalidades relacionadas con la creación de un horario y planificación de estudios sobre este. Después de lo hecho en este Sprint, se quiere seguir trabajando con el TDD, desarrollando pruebas antes si quiera de escribir el código de estas funciones.  

### Tecnologías elegidas para las pruebas unitarias
Al haber cómo principales lenguajes python (para el backend) y javascript (para el frontend), hemos decidido, también siguiendo los enlaces propuesto por el profesor, usar para las pruebas unitest y jest respectivamente. Para las demás tecnología que manejan el frontend (css y HTML), hemos decidido que no es necesario hacer estas pruebas unitarias, pues se encargan de un apartado más gráfico y estilístico que se puede ver al usar la aplicación web.
El conjunto de test creados durante este Sprint junto con un documento que ayuda a su ejecución se encuentran en las siguientes partes del proyecto:
- `tests/test_app.py`: batería provisional de pruebas para el backend usando unitest.
- `tests/app.test.js`:batería provisional de pruebas para el frontend usando node y jest.
- `tests/README.md`: instrucciones de ejecución y limitaciones.

### Proyecto visible tras este Sprint
Durante este Sprint se han implementado las historias de usuario HU01 y HU23 sobre la gestión de asignaturas. Ahora en la aplicación web hay una pestaña donde se pueden añadir, editar y eliminar asignaturas. Además cada asignatura tiene su propio espacio donde se podrá gestionar individualmente.  

 - Gestión de distintas asignaturas
<img width="768" height="700" alt="asignaturas" src="https://github.com/user-attachments/assets/47c745db-b048-4df7-9502-6e4b5c972ee5" />

 - Apartado individual por asignatura
<img width="768" height="750" alt="as" src="https://github.com/user-attachments/assets/040c12ab-e831-4f7c-bf61-3399a3f7cd39" />

## Sprint Retrospective 
**Puntos que salieron bien**  


**Problemas encontrados**  
  

**A tener en cuenta para futuros Sprints**  


