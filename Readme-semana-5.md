## Ejecucion del Proyecto (Semana 5)
* Es importante haber leido y realizado las instrucciones de las secciones  requisitos y configuracion del archivo readme.

### Kraken-node
* clonar el repositorio, ir a la carpeta e2e_ghost_kraken e instalar las dependencias.
* npm install
* npm install kraken-node -g
* npm install -g appium
* npm install -g @cucumber/cucumber@7.2.1
* npm install @cucumber/cucumber@7.2.1
* Ir al archivo properties.json y cambiar  el email y el password según el usuario que se tiene en Ghost.
* Para la ejecucion secunecial de kraken se desarrollo un codigo que copia y pega los archivos de preubas los ejecuta y los elimina post ejecucion.
* Para ejecutarlo escriba el siguiente comando: node ejecutar2.js
* Este ejecuta y confirma el resultado de la prueba, pero la ejecucion es algo lenta si por algun motivo siente que no siguio ejecutando oprima una flecha en la consola donde esta ejecutando el codigo.
* Si por algun motivo la ejecucion del codigo se cancela o se traba y cierras la ejecucion es importante validar que en la carpeta  ...\MISW-4103-Pruebas\e2e_ghost_kraken\features no existan archivos con la extencion .feature ya que de lo contrario el kraken no podra ejecutarse correctamente con el script desarrollado (adicional verificar no existan members creados).
* Es necesario ejecutar las pruebas de forma secuencial incrementalmente, si desea validar un test de forma individual debe dirigirse a la carpeta  ...\MISW-4103-Pruebas\e2e_ghost_kraken\features\features. Seleccionar la prueba que desea ejecutar copiarlo y pegarlo en ...\MISW-4103-Pruebas\e2e_ghost_kraken\features. Ejecutarlo con el comando: npx kraken-node run. (para la prueba 16 es importante que no existan miembros con el correo newmember@uniandes.edu.co, debido a que los miembros no pueden contener correos repetidos)


### Cypress 
* clonar el repositorio, ir a la carpeta e2e_ghost_cypress
* npm install -g cypress
* Instalar las dependencias con el comando npm i
* Ir al archivo params.js y cambiar  el email y el password según el usuario que se tiene en Ghost.
* Para ejecutar las pruebas ejecutar el comando: npx cypress run --headless
* Opcionalemente puede ejecutar el comanado:  npx cypress open
* Es necesario ejecutar las pruebas de forma secuencial incrementalmente (para la prueba 16 es importante que no existan miembros con el correo newmember@uniandes.edu.co, debido a que los miembros no pueden contener correos repetidos)
