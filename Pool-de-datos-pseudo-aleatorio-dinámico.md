### Escenarios

La estrategia **Pool pseudo-aleatorio dinámico** se usó para la generación de datos para 20 escenarios de prueba de las funcionalidades "Login", "Post creation" y "Tag manage"

### Generación del pool de datos pseudo-aleatorio dinámico

Para la generación del pool de datos usamos la herramienta **Mockaroo** y un script en python llamado **readmockaroo.py**

Previo a la generación de datos, actualizamos los 20 escenarios definiendo variables a las que se asignan valores desde el pool de datos. En total fueron 15 variables. Luego, en Mockaroo creamos un esquema con los 15 campos para generar valores aleatorios a cada variable como se muestra en la siguiente imagen

![image](https://user-images.githubusercontent.com/78655008/119268210-90f02a80-bbb7-11eb-93d0-55b8cebf2959.png)

Igualmente en Mockaroo, asignamos una API al esquema creado para que podamos consultarla con el script en python. El enlace de la API para consultar los datos es el siguiente [pool_mockaroo](https://my.api.mockaroo.com/week7.json?key=4134a690). Cada consulta que se hace a la API genera nuevos datos aleatorios.

El script **readmockaroo.py** consulta los datos de la API, lee la información del archivo "credentials.json", y genera el archivo **kraken_properties_mockaroo.json** el cual contiene las credenciales de accesso a Ghost e inicializa las variables con datos que se generan de forma aleatoria en Mockaroo. 

### Formato de archivos de datos

A continuación se muestra un ejemplo del archivo "kraken_properties_mockaroo.json", el cual se modifica cada que hace un llamado al script "readmockaroo.py"

![image](https://user-images.githubusercontent.com/78655008/119268509-f09b0580-bbb8-11eb-8b4b-bda1cb74ba07.png)

### Oráculos
