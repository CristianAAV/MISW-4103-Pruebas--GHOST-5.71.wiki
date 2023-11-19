## Ejecucion de pruebas con cypress

- Clonar el repositorio y dirigirse a la carpeta "e2e_ghost_cypress"
- Instalar las dependencias con el comando "npm install"
- Las pruebas de ghost tanto para la version 4.44 como 5.71 se encuentran en los folders "\cypress\e2e\4" y "\cypress\e2e\5" respectivamnte
- El archivo de configuracion se encuentra en "cypress.config.js", alli podra colocar las URLs asi como las credenciales para cada version:
![config_cypress](https://github.com/CristianAAV/MISW-4103-Pruebas--GHOST-5.71/assets/142269475/b794c75f-f536-4afe-ab4a-89ba34516476)
- Para ejecutar las pruebas para la version 4, ejecute el siguiente comando: npx cypress run --env VERSION=4 --spec "cypress/e2e/4/*.cy.js"
- Para ejecutar las pruebas para la version 5, ejecute el siguiente comando: npx cypress run --env VERSION=5 --spec "cypress/e2e/5/*.cy.js"
- Podra darse cuenta de que en cada ejecucion se almacenan las imagenes en la carpeta "\vrt"