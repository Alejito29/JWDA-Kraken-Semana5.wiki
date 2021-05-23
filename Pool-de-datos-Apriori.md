### Escenarios

La estrategia **Pool A-priori**  se uso JAVA adicional la herramienta de **https://www.mockaroo.com/** para la generacion de los archivos que se hiba usar en el programa para crear los test case con la data obtenida a traves de un random que permitia escoger x archivo acorde con el aleatorio.

### Generación de datos con Mockaroo

La generación de datos para cada uno de los escenarios se llevó a cabo usando la herramienta Mockaroo. 

La herramienta le permite escoger la opcion entre 1 a 15 generaciones, en base al dataset alojado en la ruta **Data\login_with_incorrect_user_and_password\Pool-datos** de cada test




### Formato de archivos de datos

Ambos archivos de datos se generaron en formato JSON y se guardaron en la carpeta **data** que se encuentra dentro de la carpeta **cypress**. Posteriormente fueron importados en el archivo **manage-general-settings.spec.js**.

### Oráculos

Para los escenarios de "Editar título y descripción en Configuración General" se usaron las siguientes validaciones:

![image](https://user-images.githubusercontent.com/78829003/119240095-461cd700-bb13-11eb-8f25-19f1629c00dc.png)

En verde se señalan los escenarios que se espera que pasen y en rojo los escenarios que se espera que fallen.

Para los escenarios de "Editar Lenguaje en Configuración General" se usaron las siguientes validaciones:

![image](https://user-images.githubusercontent.com/78829003/119240113-6351a580-bb13-11eb-98d9-d7fa299a77cc.png)

En verde se señalan los escenarios que se espera que pasen y en rojo los escenarios que se espera que fallen.




