**_NOTA: Siga con atención estas instrucciones para asegurarse una instalación sin problemas de estos componentes_**


## **Pre-requisitos :**


Para el correcto funcionamiento del programa es necesario tener cubiertos una serie de
requisitos, tanto hardware como software.

Los requisitos previos de software instalado para poder ejecutar el programa serían:
> Máquina Virtual Java  6.0  o superior

Los requisitos mínimos de hardware serían los siguientes:

> Procesador, al menos , Procesador Intel Core  i5-5005U

> Al menos 4 GB de memoria RAM


**Para que funcione el programa y la base de datos previamente necesitamos tener instalado una**
**serie de recursos:**

### Para Windows 
Para la instalación de java en Windows debemos dirigirnos a la pagina oficial de Java y descargar la versión de java que queramos y nos sirva para el programa.

[Descargar Java jre](https://www.java.com/es/download/ie_manual.jsp)

[Descargar Java jdk](https://www.oracle.com/es/java/technologies/javase/javase-jdk8-downloads.html)

Una vez descargado esto ejecutaremos el archivo descargado y permitimos que haga cambios en nuestro PC y le damos al botón de instalar. 
Para commprobarla abriremos una cmd y ejecutaremos el siguiente comando:

`java -version`

![java -version](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/java%20-version.png)

### Para Linux 

Para la instalación de java en Linux debemos abrir una terminal y poner los siguientes comandos:

`sudo apt-update`

para que se actualizen los repositorios

`sudo apt-get install default-jdk`

`sudo apt-get install default-jre`
 

Para comprobar que tenemos instalado Java en nuestro sistema solo debemos de ejecutar:

`java --version`

El cual nos devolverá una respuesta con nuestra versión de java instalada.

![-version](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/java%20linux.png)


### Para Mac 

Para la instalación de java en mac debemos dirigirnos a la pagina oficial de Java y descargar la versión de java que queramos y nos sirva para el programa. 

[Descargar Java jre](https://www.java.com/es/download/ie_manual.jsp)

[Descargar Java jdk](https://www.oracle.com/es/java/technologies/javase/javase-jdk8-downloads.html)

1. Descargue el archivo  
2. Haga doble clic en el archivo .dmg para iniciarlo
3. Haga doble clic en el icono de paquete para iniciar el asistente de instalación

  ![java en mac](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/java%20en%20mac%20inicio.png)

4.El asistente de instalación muestra la pantalla de bienvenida de instalación de Java. Haga clic en Siguiente 
5. Una vez finalizada la instalación, aparece una pantalla de confirmación. Haga clic en Cerrar para terminar el proceso de instalación.

![java en mac](https://github.com/RubenGonz/PokemonDb/blob/main/Imagenes/Wiki/java%20en%20mac%20fin.png)

### **Ejecución**

Una vez realizadas las tareas mencionadas anteriormente, se ejecutará el fichero .jar que se crea
cuando se compila el programa y se nos cargará la base de datos automáticamente.

También se necesitará que el cliente tenga como único requisito una conexión a Internet para poder
acceder a la página web y para poder realizar sus compras.

 ### [Descargar PokemonDb](https://drive.google.com/file/d/17xxjRkus36oG_6Ysku2PfVXFijJQv47U/view?usp=sharing)
 
### Windows  

`cd java -jar PokemonApp-1.0-SNAPSHOT.jar`

### Linux

`cd java -jar PokemonApp-1.0-SNAPSHOT.jar`

### Mac

`cd java -jar PokemonApp-1.0-SNAPSHOT.jar`

Una vez descomprimido el archivo que contiene la aplicación la abriremos en algún Ide como por ejemplo Visual Studio Code y usando la terminal accederemos hasta la carpeta llamada "Pokemon" usando:

`cd .\Pokemon\`

Una vez situados en esta carpeta solo tendrá que ejecutar el comando:

`mvn clean install jetty:run`

Cuando se termine de ejecutar el comando tendremos que acceder a nuestro navegador favorito y escribir en el navegador su localhost, de forma predeterminada es:

http://localhost:8080/

Con esto ya estarémos dentro de la página web de PokemonDb.

Si necesita ayuda con el uso de la página web consulte el [manual de usuario](https://github.com/RubenGonz/PokemonDb/wiki/Manual-del-Usuario)
