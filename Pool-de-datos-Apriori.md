### Escenarios

La estrategia **Pool A-priori**  se uso JAVA adicional la herramienta de **https://www.mockaroo.com/** para la generacion de los archivos que se iba usar en el programa para crear los test case con la data obtenida a través de un random que permite escoger x archivo acorde con el aleatorio.

### Generación de datos con Mockaroo

La generación de datos para cada uno de los escenarios se llevó a cabo usando la herramienta Mockaroo. 

La herramienta le permite escoger la opcion entre 1 a 15 generaciones, en base al dataset alojado en la ruta **Data\login_with_incorrect_user_and_password\Pool-datos** de cada test

![Ejemplo](https://user-images.githubusercontent.com/78820446/119267459-520ca580-bbb4-11eb-9582-c55947a82207.JPG)



### Formato de archivos de datos

Ambos archivos de datos se generaron en formato JSON y se guardaron en la carpeta **data** que se encuentra dentro de la carpeta **Kraken  del proyecto**. Posteriormente fueron leídos por el programa para generar los archivos y modificar la información con la data obtenida.

Archivo de configuración **Config.Properties** En este caso archivo se ubica las propiedades que van ser modificadas acorde  con el test escogido, adicional los parámetros que van ser reemplazados.

![propertiesJPG](https://user-images.githubusercontent.com/78820446/119267560-d101de00-bbb4-11eb-8e49-357d2307a28b.JPG)

Antes de la ejecucion del programa 
![Test](https://user-images.githubusercontent.com/78820446/119267648-2a6a0d00-bbb5-11eb-941e-13fd222cc6c5.JPG)

Después de la ejecución del programa 

![Despues](https://user-images.githubusercontent.com/78820446/119267709-63a27d00-bbb5-11eb-8c05-b38e4ba2535e.JPG)

En caso que deseen revisar el código fuente generado lo pueden encontrar aca **https://github.com/Alejito29/JWDA-Java-Semana7**

## Pasos para ejecutar el Generador.jar

* Clonar el repositorio **https://github.com/Alejito29/JWDA-Kraken-Semana5**

* Ubicarse en la rama **feature/ag_kraken_data**

* Abrir el ejecutable **Generador.jar** que se encuentra en la raiz del proyecto, en caso de ser sistema operativo linux debe ejecutarlo con la terminal, si es mac o windows unicamente debe darle doble click, como requisito es necesario que tenga instalado JAVA  1.7.

![Evidenica jar2](https://user-images.githubusercontent.com/78820446/119274217-70829900-bbd4-11eb-989e-1825cb0150da.png)


* Por ultimo debe escoger el nombre del test, cuantas veces se va repetir la creacion y quetipo de dato desea. Con el jar podra crear diferentes tipos de datos, en este caso usted define cuanto dataset desea generar, aunque si genera el maximo cubriria los casos solicitados solo que se demoraria la ejecucion.

 ![Evidenica jar](https://user-images.githubusercontent.com/78820446/119274137-1bdf1e00-bbd4-11eb-9f1e-ab7cb971bb13.png)

## Video de explicacion 

En este enlace podrán encontrar un pequeño video donde explicamos la forma de  generar los datos antes de ejecutar los test de las diferentes formas

https://uniandes-my.sharepoint.com/:v:/g/personal/w_gonzalezg_uniandes_edu_co/ETYtwFw3lEFLjWN-SzKbImQBu4IktCsbP3a2f1IC2nfqHw?e=L7I2kB


## Explicacion del codigo creado 

Este proyecto fue desarrollado con java 1.7 y maven, una ves clone el repo **https://github.com/Alejito29/JWDA-Java-Semana7** van encontrar lo siguiente 

* Aca esta el pom con las librerías empleadas

![Codigo ](https://user-images.githubusercontent.com/78820446/119270659-60ae8900-bbc3-11eb-8a78-add2e3e26515.JPG)

* Ahora en la clase **Utilities** esta todas las funcionalidades genéricas que empleamos para crear los archivos, leer el archivo, crear los modelos y entidades

![Utilitdades](https://user-images.githubusercontent.com/78820446/119270724-a703e800-bbc3-11eb-9e45-f813861b1ee5.JPG)

* En la clase modelo encontra las entidades que son mapeadas adicionar equivalentes a las clases 

![modelo](https://user-images.githubusercontent.com/78820446/119270751-c9960100-bbc3-11eb-813f-a453b65d78a0.JPG)

* En la clase Generador van encontrar la lógica y el formulario creado 

![Generadir](https://user-images.githubusercontent.com/78820446/119270792-0104ad80-bbc4-11eb-85c2-91349bc3d1ea.JPG)

De esta parte  el método donde se crean las funcionalidades y se validan los diferentes casos son los siguientes 

Este metodo (jButton1ActionPerformed) valida la parte cuando le da click en generar y desencadena todo el proceso
![metodo 1](https://user-images.githubusercontent.com/78820446/119270820-37422d00-bbc4-11eb-80b4-203cd2f17954.JPG)

Este método valida las opciones digitadas y empieza a crear los datos acorde con lo solicitado 

![Captura2](https://user-images.githubusercontent.com/78820446/119270878-88522100-bbc4-11eb-846d-084b0b3d0dde.JPG)

* En el caso de **Pool de datos a-priori** este es el método que crea un random y mapea al objeto correspondiente 

Ejemplo login

```
List<Login> data = new Gson().fromJson(getModel(6, "/Pool-datos/"), new TypeToken<List<Login>>() {
                      }.getType());
```

Método que generar random y clase 

```
 private String getModel(int random, String folder) throws IOException {
        int indexFile = (int) (Math.random() * random);
        String fileRead = pathSystem.endsWith("/")
                ? (pathSystem + "Data/" + caseTest.getSelectedItem().toString() + folder
                + caseTest.getSelectedItem().toString() + "_" + indexFile + ".json")
                : (pathSystem + "/Data/" + caseTest.getSelectedItem().toString() + folder
                + caseTest.getSelectedItem().toString() + "_" + indexFile + ".json");
        logger.info("Se va leer el siguiente archivo " + fileRead);
        return Utilities.readFile(fileRead);
    }

```

* En el caso de **Pseudo** este es el método que crea las clases haciendo uso de **PodamFactory**

Esto son los métodos relevantes  que hacen el proceso

```

List<Login> dtaLogin = new ArrayList<>();
                        for (int i = 0; i < Integer.parseInt(iterationsIndex.getSelectedItem().toString()); i++) {
                            dtaLogin.add(Utilities.generateDataAleatoriaLogin());
                        }

```

```

public static Login generateDataAleatoriaLogin() {
        PodamFactory factory = new PodamFactoryImpl();
        Login login = factory.manufacturePojo(Login.class);
        String correo = login.getPassword() + "@gmail.com";
        login.setUser(correo);
        return login;
    }

```

* En el caso de **Aleatorio** esta son los snippets de código que usamos para crear el dato con **PodamFactory**


```

List<Login> loginAleatoria = new ArrayList<>();
                        for (int i = 0; i < Integer.parseInt(iterationsIndex.getSelectedItem().toString()); i++) {
                            Login dtoModel = Utilities.generateDataAleatoriaLogin();
                            Login login = new Login();
                            login.setUser(dtoModel.getUser());
                            int randomOpcion = (int) (Math.random() * 4);
                            switch (randomOpcion) {
                                case 0:
                                    login.setPassword(Utilities.generateDataAleatoriaString());
                                    break;
                                case 1:
                                    login.setPassword(String.valueOf(Utilities.generateDataAleatoriaInteger()));
                                    break;
                                case 2:
                                    login.setPassword(String.valueOf(Utilities.generateDataAleatoriaDate()));
                                    break;
                                default:
                                    login.setPassword(
                                            (String.valueOf(Utilities.generateDataAleatoriaDate()) + Utilities.generateDataAleatoriaInteger() + Utilities.generateDataAleatoriaString()));

                            }
                            loginAleatoria.add(login);
                        }



```

```

    public static String generateDataAleatoriaString() {
        PodamFactory factory = new PodamFactoryImpl();
        return factory.manufacturePojo(String.class);
    }

    public static Date generateDataAleatoriaDate() {
        PodamFactory factory = new PodamFactoryImpl();
        return factory.manufacturePojo(Date.class);
    }

    public static Integer generateDataAleatoriaInteger() {
        PodamFactory factory = new PodamFactoryImpl();
        return factory.manufacturePojo(Integer.class);
    }


```


### Oráculos

Se realizó una validación de los límites de algunos de los escenarios de pruebas para la defición del oráculo, los cuales se muestran en la siguiente tabla

![image](https://user-images.githubusercontent.com/78655008/119274359-1b935280-bbd5-11eb-858b-2be6cd491b64.png)





