### Escenarios

La estrategia **Pool pseudo-aleatorio dinámico** se usó para la generación de datos para 20 escenarios de prueba de las funcionalidades "Login", "Post creation" y "Tag manage"

### Generación del pool de datos pseudo-aleatorio dinámico

Para la generación del pool de datos usamos la herramienta **Mockaroo** y un script en python llamado "readmockaroo.py"

Previo a la generación de datos, actualizamos los 20 escenarios definiendo variables a las que se asignan valores desde el pool de datos. En total fueron 15 variables. Luego, en Mockaroo creamos un esquema con los 15 campos para generar valores aleatorios a cada variable como se muestra en la siguiente imagen

![image](https://user-images.githubusercontent.com/78655008/119267844-ea575a00-bbb5-11eb-9a3c-23cf8c0917e7.png)

Igualmente en Mockaroo, asignamos una API al esquema creado para que podamos consultarla con el script en python. La URL para consultar los datos es la siguiente [pool_mockaroo](https://my.api.mockaroo.com/week7.json?key=4134a690)



### Formato de archivos de datos

Ambos archivos de datos se generaron en formato JSON y se guardaron en la carpeta **data** que se encuentra dentro de la carpeta **cypress**. Posteriormente fueron importados en el archivo **manage-general-settings.spec.js**.

### Oráculos
