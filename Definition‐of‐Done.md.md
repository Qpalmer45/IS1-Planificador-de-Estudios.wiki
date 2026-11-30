## Definición de «Terminado» (Definition of Done)

Una historia de usuario del Planificador de Estudios se considera terminada cuando cumple todos los criterios aplicables de esta lista.

- **Código en GitHub.** El código de la historia está en su rama de trabajo y se integra en `main` del repositorio del proyecto después de la revisión.

- **Revisión por otro integrante.** Al menos un compañero distinto del autor revisa el código antes de integrarlo en `main`.

- **Comprobación en el navegador.** Si la historia afecta a la interfaz, se prueba el flujo en local y se comprueba que funciona sin errores en el navegador.

- **Persistencia y API.**
  - **SQLite.** Si la historia guarda o modifica datos, se comprueba que los cambios se conservan correctamente.
  - **API REST.** Si la historia añade o modifica endpoints, se comprueba que responden como se espera y que la interfaz puede utilizarlos sin errores cuando corresponda.

- **Pruebas automatizadas.** Se implementan las pruebas que correspondan a la historia y se ejecutan con éxito. En el proyecto se usa `unittest` para el backend y Jest para las pruebas de interfaz.