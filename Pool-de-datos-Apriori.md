### Escenarios

La estrategia **Pool A-priori**  se uso JAVA adicional la herramienta de **https://www.mockaroo.com/** para la generacion de los archivos que se hiba usar en el programa para crear los test case con la data obtenida a traves de un random que permitia escoger x archivo acorde con el aleatorio.

### Generación de datos con Mockaroo

La generación de datos para cada uno de los escenarios se llevó a cabo usando la herramienta Mockaroo. 

La herramienta le permite escoger la opcion entre 1 a 15 generaciones, en base al dataset alojado en la ruta **Data\login_with_incorrect_user_and_password\Pool-datos** de cada test

![Ejemplo](https://user-images.githubusercontent.com/78820446/119267459-520ca580-bbb4-11eb-9582-c55947a82207.JPG)



### Formato de archivos de datos

Ambos archivos de datos se generaron en formato JSON y se guardaron en la carpeta **data** que se encuentra dentro de la carpeta **Kraken  del proyecto**. Posteriormente fueron leidos por el programa para generar los archivos y modificar la informacion con la data obtenida.

Archivo de configuracion **Config.Properties** En este caso archivo se ubica las propiedades que van ser modificadas acorde  con el test escogido, adicional los parametros que van ser reemplazados.

![propertiesJPG](https://user-images.githubusercontent.com/78820446/119267560-d101de00-bbb4-11eb-8e49-357d2307a28b.JPG)

Antes de la ejecucion del programa 
![Test](https://user-images.githubusercontent.com/78820446/119267648-2a6a0d00-bbb5-11eb-941e-13fd222cc6c5.JPG)

Despues de la ejecucion del programa 

![Despues](https://user-images.githubusercontent.com/78820446/119267709-63a27d00-bbb5-11eb-8c05-b38e4ba2535e.JPG)

En caso que desen revisar el codigo fuente generado lo pueden encontrar aca **https://github.com/Alejito29/JWDA-Java-Semana7**

## Video de explicacion 

En este enlace podran encontrar un pequeño video donde explicamos la forma de  generar los datos antes de ejecutar los test de forma apriori


https://uniandes-my.sharepoint.com/:v:/g/personal/w_gonzalezg_uniandes_edu_co/ETYtwFw3lEFLjWN-SzKbImQBu4IktCsbP3a2f1IC2nfqHw?e=L7I2kB


### Oráculos

Para los escenarios de "Editar título y descripción en Configuración General" se usaron las siguientes validaciones:

![image](https://user-images.githubusercontent.com/78829003/119240095-461cd700-bb13-11eb-8f25-19f1629c00dc.png)

En verde se señalan los escenarios que se espera que pasen y en rojo los escenarios que se espera que fallen.

Para los escenarios de "Editar Lenguaje en Configuración General" se usaron las siguientes validaciones:

![image](https://user-images.githubusercontent.com/78829003/119240113-6351a580-bb13-11eb-98d9-d7fa299a77cc.png)

En verde se señalan los escenarios que se espera que pasen y en rojo los escenarios que se espera que fallen.




