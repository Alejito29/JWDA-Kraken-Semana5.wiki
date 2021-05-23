### Escenarios

La estrategia **Pool pseudo-aleatorio dinámico** se usó para la generación de datos para 20 escenarios de prueba de las funcionalidades "Login", "Post creation" y "Tag manage"

### Generación del pool de datos pseudo-aleatorio dinámico

Para la generación del pool de datos usamos la herramienta **Mockaroo** y un script en python llamado **readmockaroo.py**

Previo a la generación de datos, actualizamos los 20 escenarios definiendo variables a las que se asignan valores desde el pool de datos. En total fueron 15 variables. Luego, en Mockaroo creamos un esquema con los 15 campos para generar valores aleatorios a cada variable como se muestra en la siguiente imagen

![image](https://user-images.githubusercontent.com/78655008/119268210-90f02a80-bbb7-11eb-93d0-55b8cebf2959.png)

Igualmente en Mockaroo, asignamos una API al esquema creado para que podamos consultarla con el script en python. El enlace de la API para consultar los datos es el siguiente [pool_mockaroo](https://my.api.mockaroo.com/week7.json?key=4134a690). Cada consulta que se hace a la API genera nuevos datos aleatorios.

El script **readmockaroo.py** consulta los datos de la API, lee la información del archivo "credentials.json", y genera el archivo **kraken_properties_mockaroo.json** el cual contiene las credenciales de accesso a Ghost e inicializa las variables con datos que se generan de forma aleatoria en Mockaroo. 

![image](https://user-images.githubusercontent.com/78655008/119274355-16ce9e80-bbd5-11eb-8831-80bc8974bdcd.png)

### Formato de archivos de datos

A continuación se muestra un ejemplo del archivo "kraken_properties_mockaroo.json", el cual se modifica cada que hace un llamado al script "readmockaroo.py" con el comando **python3 readmockaroo.py**

![image](https://user-images.githubusercontent.com/78655008/119274338-fc94c080-bbd4-11eb-8098-a4376a39c9db.png)

### Oráculos

Se realizó una validación de los límites de algunos de los escenarios de pruebas para la defición del oráculo, los cuales se muestran en la siguiente tabla

![image](https://user-images.githubusercontent.com/78655008/119274359-1b935280-bbd5-11eb-858b-2be6cd491b64.png)