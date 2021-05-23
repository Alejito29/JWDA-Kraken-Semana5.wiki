### Escenarios

La estrategia **Pool A-priori** se usó para la generación de datos generando la opcion entre 1 a 15 archivos generados con la estrategia **Pool A-priori**, basados con los archivos creados con mockaron **https://www.mockaroo.com/**

### Generación de datos con Mockaroo

La generación de datos para cada uno de los escenarios se llevó a cabo usando la herramienta Mockaroo. 

Para la generación de datos con los escenario  "login_with_incorrect_user_and_password, login-with-valid-user-and-invalid-password, post_creation_new_post_button, post_creation_new_post_button_title_over_limit, post_creation_plus_button, post_creation_plus_button_title_over_limit, tag_manage_add_metadata_to_tag, tag_manage_create_new_tag"  se crearon dos campos y uno para los demas escenarios.

Resultado de los archivos creados 



### Formato de archivos de datos

Ambos archivos de datos se generaron en formato JSON y se guardaron en la carpeta **data** que se encuentra dentro de la carpeta **cypress**. Posteriormente fueron importados en el archivo **manage-general-settings.spec.js**.

### Oráculos

Para los escenarios de "Editar título y descripción en Configuración General" se usaron las siguientes validaciones:

![image](https://user-images.githubusercontent.com/78829003/119240095-461cd700-bb13-11eb-8f25-19f1629c00dc.png)

En verde se señalan los escenarios que se espera que pasen y en rojo los escenarios que se espera que fallen.

Para los escenarios de "Editar Lenguaje en Configuración General" se usaron las siguientes validaciones:

![image](https://user-images.githubusercontent.com/78829003/119240113-6351a580-bb13-11eb-98d9-d7fa299a77cc.png)

En verde se señalan los escenarios que se espera que pasen y en rojo los escenarios que se espera que fallen.




