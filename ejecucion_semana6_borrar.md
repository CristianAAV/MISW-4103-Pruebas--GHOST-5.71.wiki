## VRT - Escenarios seleccionados:
| Escenario   | Herramienta |
|-------------|-------------|
| escenario01 | ResembleJS  |
| escenario03 | ResembleJS  |
| escenario07 | ResembleJS  |
| escenario09 | ResembleJS  |
| escenario12 | BackstopJS  |
| escenario15 | BackstopJS  |
| escenario16 | BackstopJS  |
| escenario17 | BackstopJS  |
| escenario18 | BackstopJS  |
| escenario20 | BackstopJS  |
## GHOST
- Crear el contenedor para la version 4.44 con el siguiente comando: docker run -d --name ghostv4 -e NODE_ENV=development -e url=http://localhost:3001 -p 3004:2368 ghost:4.44
- Crear el contenedor para la version 571 con el siguiente comando: docker run -d --name ghostv5 -e NODE_ENV=development -e url=http://localhost:3001 -p 3005:2368 ghost:5.71
- Crear las credenciales correspondientes en cada version, las mismas se colocaran en el archivo "e2e_ghost_cypress\cypress.config.js" en el siguiente paso.
## Ejecucion de pruebas con cypress
- Clonar el repositorio y dirigirse a la carpeta "e2e_ghost_cypress"
- Instalar las dependencias con el comando "npm install"
- Las pruebas de ghost tanto para la version 4.44 como 5.71 se encuentran en los folders "\cypress\e2e\4" y "\cypress\e2e\5" respectivamnte
- El archivo de configuracion se encuentra en "cypress.config.js", alli podra colocar las URLs asi como las credenciales para cada version:![config_cypress](https://github.com/CristianAAV/MISW-4103-Pruebas--GHOST-5.71/assets/142269475/b794c75f-f536-4afe-ab4a-89ba34516476)
- Borrar el folder "vrt" antes de ejecutar las pruebas
- Para ejecutar las pruebas para la version 4, ejecute el siguiente comando: npx cypress run --env VERSION=4 --spec "cypress/e2e/4/*.cy.js"
- Para ejecutar las pruebas para la version 5, ejecute el siguiente comando: npx cypress run --env VERSION=5 --spec "cypress/e2e/5/*.cy.js"
- Las imagenenes correspondientes a cada prueba se almacenan en la carpeta "\vrt\[version_ghost]"

## Analisis de regresion visual con Resemble.js
- Una vez clonado el repositorio dirigirse a la carpeta "vrt_resemble"
- Instalar las dependencias con el comando "npm install"
- Haber ejecutado las pruebas con cypress (seccion: "Ejecucion de pruebas con cypress") para la version 4 y 5
- El archivo de configuracion se encuentra en el archivo "config.json"
![configuracion_resemble](https://github.com/CristianAAV/MISW-4103-Pruebas--GHOST-5.71/assets/142269475/0f76f949-7c05-41d4-b818-c7ba4f0c090c)
    - resultsPath: folder donde se colocaran los resultados
    - pathImagesGhostV4: folder de imagenes de las pruebas de la version 4
    - pathImagesGhostV5: folder de imagenes de las pruebas de la version 5
    - escenariosVrt: arreglo con los nombres de los escenarios que se desean visualizar en el reporte, en caso de colocar un arreglo vacio, se visualizaràn todos los escenarios
    - porcentajeDiferencia : elimina todas las comparaciones menores a este porcentaje, si se especifica "0" no elimina nada
- Para ejecutar el proceso de regresion visual, ejecute el comando: node index.js
- Para visualizar los resultados dirijase al folder "results", se habra generado un archivo "report.html" en el cual se muestran losresultados
