### Escenarios

La estrategia **Aleatoria**  se  uso la combinación de **Faker** y **PodamFactory** a traves del jar para generar los artefactos modificando la data.

### Generación de datos con PodamFactory

La generación de datos para cada uno de los escenarios se llevó a cabo usando la herramienta PodamFactory para la aleatoria

La herramienta le permite escoger la opcion entre 1 a 15 generaciones, en base al dataset que se crea de forma dinamica con **PodamFactory**, se deja un archivo creado en la capreta aleatoria para evidenciar que efectivamente se creo un modelo aleatorio.

![Ejemplo](https://user-images.githubusercontent.com/78820446/119267459-520ca580-bbb4-11eb-9582-c55947a82207.JPG)

En este caso para los que los archivos originales se dejo el faker que usaba el proyecto, ejemplo

Feature: Create a post using new button

```
  @user1 @web
  Scenario: As a user I create a post using 'New post' button on posts list
    Given I set scenario "Post_creation_new_post_button" and version app "3.42.5"
    Given I navigate to page "http://localhost:2368/ghost/#/signin"
    Then I enter "Kraken1@gmail.com" into input field having id "ember8"
    Then I enter "Kraken1*" into input field having id "ember10"
    Then I click on element having id "ember12"
    Then I should see text "View site"
    Then I click on element having xpath "//a[@href='#/posts/']"
    Then I click on element having css selector ".gh-btn.gh-btn-green.ember-view"
    Then I enter "" into input field having css selector ".gh-editor-title"
    Then I enter "$name_2" into input field having css selector ".koenig-editor__editor"
    Then I enter "$name_1" into input field having css selector ".gh-editor-title"
    Then I click on element having css selector ".gh-publishmenu-trigger"
    Then I click on element having css selector ".gh-publishmenu-button"
    Then I should see text "Saving failed: Title cannot be longer tha 255 characters."

```

Alli evidenciamos faker en la linea **Then I enter "$name_1" into input field having css selector ".gh-editor-title"** y **Then I enter "$name_2" into input field having css selector ".koenig-editor__editor"**

### Codigo que empleamos para generar la aleatoridad 

En este pantallazo evidenciamos los diferentes tipos aleatorios que podremos tener con PodamFactory , en el cual eran remplazados cada campo invocando cada funcionalidad.

![Aleatoriedad](https://user-images.githubusercontent.com/78820446/119270370-fba66380-bbc1-11eb-971d-3d6a73cd4b50.JPG)

Funcionalidad donde se creaba la aleatoridad de datos

![Codigo random](https://user-images.githubusercontent.com/78820446/119270425-445e1c80-bbc2-11eb-8b6a-a854dcd3af22.JPG)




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

* Aca esta el pom con las librerias empleadas

![Codigo ](https://user-images.githubusercontent.com/78820446/119270659-60ae8900-bbc3-11eb-8a78-add2e3e26515.JPG)

* Ahora en la clase **Utilities** esta todas las funcionalidades genericas que empleamos para crear los archivos, leer el archivo, crear los modelos y entidades

![Utilitdades](https://user-images.githubusercontent.com/78820446/119270724-a703e800-bbc3-11eb-9e45-f813861b1ee5.JPG)

* En la clase modelo encontra las entidades que son mapedas adcionar equivalentes a las clases 

![modelo](https://user-images.githubusercontent.com/78820446/119270751-c9960100-bbc3-11eb-813f-a453b65d78a0.JPG)

* En la clase Generador van encontrar la logica y el formulario creado 

![Generadir](https://user-images.githubusercontent.com/78820446/119270792-0104ad80-bbc4-11eb-85c2-91349bc3d1ea.JPG)

De esta parte  el metodo donde se crean las funcionalidades y se valdian los diferentes casos son los siguientes 

Este metodo (jButton1ActionPerformed) valida la parte cuando le da click en generar y desencadena todo el proceso
![metodo 1](https://user-images.githubusercontent.com/78820446/119270820-37422d00-bbc4-11eb-80b4-203cd2f17954.JPG)

Este metodo valida las opciones digitadas y empieza a crear los datos acorde con lo solicitado 

![Captura2](https://user-images.githubusercontent.com/78820446/119270878-88522100-bbc4-11eb-846d-084b0b3d0dde.JPG)

* En el caso de **Pool de datos a-priori** este es el metodo que crea un random y mapea al objeto correspondiente 

Ejemplo login

```
List<Login> data = new Gson().fromJson(getModel(6, "/Pool-datos/"), new TypeToken<List<Login>>() {
                      }.getType());
```

Metodo que generar random y clase 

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

* En el caso de **Pseudo** este es el metodo que crea las clases haciendo uso de **PodamFactory**

Esto son los metodos relevantes  que hacen el proceso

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

* En el caso de **Aleatorio** esta son los snipets de codigo que usamos para crear el dato con **PodamFactory**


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




