# Descripcion de la Generacion de datos:

Para esta entrega se implementaron casos de prueba utilizando las siguientes estrategias de generacion de datos:
* 33 casos de prueba implementadas con Cypress con la estrategia “pool de datos a-priori”
* 36 casos de preuba implementadas con Cypress con la estrategia “pool de datos (pseudo) aleatorio dinámico”. 
* 51 casos de preuba implementadas con Kraken con la estrategia “escenario aleatorio”.

A continuación, se detalla para cada caso la estrategia de generación de datos utilizada:

## a. Estrategia pool de datos a-priori

Para la generación previa de datos, utilizamos Cypress para realizar las pruebas e2e y Mockaroo para la generacion de datos, creando los esquemas y APIs requeridos para las pruebas en con esta ultima. Se construyo un script denominado “regenerar_data_pool_apriori.js” para hacer una peticion a la API y almacenar los archivos JSON en la carpeta fixtures (paso opcional y previo a la ejecucion de pruebas).

Antes de ejecutarse cada prueba (metodo “before”), se leyeron los datos previamente generados.

## b. Estrategia pool de datos (pseudo) aleatorio dinámico
Para la generación previa de datos, utilizamos Cypress para realizar las pruebas e2e y Mockaroo para la generacion de datos, creando los esquemas y APIs requeridos para las pruebas en con esta ultima.

En cada iteracion se generan dinamicamnte los datos pseudoaleatorios, de modo que antes de ejecutarse cada prueba (metodo “before”), se realiza una peticion a la API previamente implmentada, y se leen los datos requeridos para el escenario.

## c.  Estrategia escenario aleatorio.
Para el escenario con datos aleatorios utilizamos Kraken para realizar las pruebas e2e y la libreria FakerJS generacion de datos aleatorios. En cada paso o instruccion de la prueba en la cual se requiere el ingreso de datos se genera un dato aleatorio en tiempo de ejecucion con FakerJS, llamando a los metodos necesarios de esta libreria dependiendo de si se necesita un numero, cadena de texto, url, etc.