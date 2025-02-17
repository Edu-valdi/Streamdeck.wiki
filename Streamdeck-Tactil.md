![Stream Deck](https://content.instructables.com/F4A/XSQK/KHRPDI3V/F4AXSQKKHRPDI3V.jpg)

#  Descripción del Proyecto

Este proyecto tiene como objetivo desarrollar un **Stream Deck** basado en **ESP32** con conectividad **Bluetooth** y una pantalla **TFT táctil**. Permitirá la configuración de botones macro personalizados para facilitar tareas en el ordenador.

##  Introducción

Estamos acabando nuestro segundo año de la FP superior "Mantenimiento Electrónico" y nos han encargado como proyecto final crear 2 prototipos de Streamdeck. Uno funciona con botones y el otro funciona con una pantalla TFT táctil de 3.5 pulgadas. Si han leído el título, sabrán que este apartado hablará de cómo crear la versión táctil, la cual se puede hacer de 2 maneras: de forma manual y de forma automática. Si decides hacerlo de forma automática, que es más fácil, lee el tutorial a partir del apartado "Forma Automática". Pero si eres un friki de la programación, puedes hacerlo de forma manual, lo cual da más posibilidades a la hora de modificar el programa a tu gusto pero también da la posibilidad de que se generen errores al cargar el programa. Sin más que decir, primero hablaré de la forma manual.


### 🔵 CARGAR EL SOFTWARE MANUALMENTE

## ¿Qué es este proyecto?

Un dispositivo programable que permite automatizar funciones en el ordenador mediante botones táctiles.

## ¿Para qué sirve?

Ideal para streamers, creadores de contenido y usuarios que requieren accesos directos configurables.

## Componentes principales

- **ESP32_WROOM** - [Amazon](https://www.amazon.com/Espressif-ESP32-DevKitC-VE-Development-Board/dp/B087TNPQCV?keywords=esp32%2Bdevkitc&qid=1663419404&sr=8-4&linkCode=sl1&tag=dustinwatts-20&linkId=a327b89681f8809ef0add665b971fd1a&language=en_US&ref_=as_li_ss_tl&th=1)
- **Pantalla TFT táctil de 3.5 pulgadas con el controlador de pantalla ILI9488 y tactil XPT2046 ** - [Amazon](https://www.amazon.com/Fafeicy-Display-Peripheral-Interface-ILI9488/dp/B08CN6M9VC?&linkCode=sl1&tag=dustinwatts-20&linkId=ecef8f4fe4bf790a96cec93de30ac51c&language=en_US&ref_=as_li_ss_tl)

## Materiales y Hardware

### Lista de componentes

- ESP32
- Pantalla TFT táctil 3.5” (Asegúrate que sea táctil y tenga controlador de pantalla ILI9488 y táctil XPT2046) (los controladores de pantalla solo son importantes si cargas el software de forma automática ya que de esta forma no se puede editar el software y este esta diseñado para funcionar con cierto material , si lo haces de forma manual puedes descargar y editar las liberas correspondientes a las características de tu pantalla. 
- Cable micro USB a USB 
- Cables de Arduino
- Protoboard
- PCB (opcional) - [PCB Dustin Watts Gerber](https://github.com/DustinWatts/ESP32_TFT_Combiner)
- O puedes descargarte el archivo "taktil" que es un archivo de Proteus 8 el cual puedes modificar a gusto y generar el Gerber del mismo dentro del programa.

## Esquemáticos y diagramas de conexión

Aquí se presentan los esquemáticos y diagramas de conexión para montar el proyecto correctamente. Dependiendo del método de construcción (manual o automático), se pueden usar diferentes configuraciones de cableado.

- Si optas por el método manual, sigue el diagrama de conexiones tradicional con cables jumper y protoboard.
- Si decides hacerlo de forma automática, puedes descargar la PCB lista para fabricar desde el siguiente enlace: [PCB Dustin Watts](https://github.com/DustinWatts/ESP32_TFT_Combiner).

Además, puedes utilizar el archivo **"taktil"** en Proteus 8 para visualizar, modificar y generar tu propio archivo Gerber a medida.

### Imágenes Esquemáticas

- **Esquema de Conexión 1**  
  ![Esquema 1](https://content.instructables.com/F2E/9QOG/KHDEXZVW/F2E9QOGKHDEXZVW.png)

- **Esquema de Conexión 2**  
  ![Esquema 2](https://content.instructables.com/F5U/M0D7/KJ2UUSVT/F5UM0D7KJ2UUSVT.png)

## Instalación de las bibliotecas IDE de Arduino (solo si decides hacerlo de forma manual)

![Instalación de bibliotecas](https://content.instructables.com/FVC/E674/KHDEY0QK/FVCE674KHDEY0QK.png?auto=webp&frame=1&width=1024&fit=bounds&md=MjAyMC0xMS0xMSAxMTo0ODo0Ni4w)


1. Descargar e instalar **Arduino IDE**.
2. Agregar soporte para **ESP32** en el gestor de tarjetas.
3. Cargar el código en el ESP32. El código es "Freetouchdeck".

### Instalación del núcleo Arduino IDE ESP32

1. Vaya a Arduino → Preferencias y haga clic en el icono detrás del campo de entrada para URL de Administradores de Tableros Adicionales.
2. Copie y pegue el siguiente enlace (sin comillas) en el cuadro emergente:

https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json


3. Haga clic en Aceptar y Aceptar.
4. Vaya a Herramientas → Tablero → Administrador de tablero y busque "ESP32". Instale la última versión y haga clic en "Cerrar".

### Instalación de las librerías necesarias

FreeTouchDeck usa unas pocas (algunos podrían llamar a 6 más que unas pocas) bibliotecas. Tres de estas bibliotecas se pueden instalar a través del Administrador de bibliotecas. Vaya a Sketch → Incluir biblioteca → Administrar bibliotecas y busque e instale las siguientes bibliotecas:

- Adafruit-GFX-Biblioteca
- TFT_eSPI
- ArduinoJson

Las otras tres bibliotecas deben descargarse manualmente. Para cada uno de ellos, el proceso es el mismo, por lo que describiré solo uno de ellos.

1. Vaya a [ESP32-BLE-Keyboard GitHub](https://github.com/T-vK/ESP32-BLE-Keyboard), haga clic en "Lanzamientos" y debajo de la última versión, haga clic en "Evaluaciones" y "Descargar _libraryname_.ZIP".
2. En el IDE de Arduino, vaya a Sketch → Incluir Biblioteca → Agregar biblioteca .ZIP. También puede descomprimir directamente la carpeta en el .zip en su carpeta de bibliotecas (generalmente "Documentos/Arduino/bibliotecas").

Repita el procedimiento para las siguientes bibliotecas:

- [ESPAsyncWebServer](https://github.com/me-no-dev/ESPAsyncWebServer)
- [AsyncTCP](https://github.com/me-no-dev/AsyncTCP)

Si no hay ninguna versión, en la página principal haga clic en "Código" y luego en "Descargar ZIP".

## Configuración de la pantalla TFT

- **Configuración de la pantalla 1**  
![Configuración 1](https://content.instructables.com/FDF/G6MP/KHDEY4BM/FDFG6MPKHDEY4BM.png)

- **Configuración de la pantalla 2**  
![Configuración 2](https://content.instructables.com/FMZ/7AUA/KHDEY4CM/FMZ7AUAKHDEY4CM.png)


Antes de compilar y subir el boceto de FreeTouchDeck.ino, tendrás que editar el archivo user_setup.h incluido con la biblioteca TFT_eSPI. Esto se puede encontrar en la carpeta de su cuaderno de bocetos de Arduino en "bibliotecas". Si no ha cambiado el nombre de la carpeta de la biblioteca TFT_eSPI, el archivo user_setup.h se puede encontrar en TFT_eSPI-master. Aquí tendrás que descomentar las líneas que se aplican a tu configuración de hardware.

Para facilitar las cosas, puede encontrar el archivo user_setup.h que necesitará para este proyecto en el repositorio descargado en la carpeta "user_setup.h Examples". Copie el archivo "ESP32_Dev_Kit_V1_ILI9488_Resistive.h" en "/TFT_eSPI-master/". Cambie el nombre del "User_Setup.h" que ya está allí a "User_Setup.old" (de esta manera conserva el original en caso de que algo salga mal). Ahora cambie el nombre de "ESP32_Dev_Kit_V1_ILI9488_Resistive.h" a "User_Setup.h". (<- ¡Distingue entre mayúsculas y minúsculas!) Guarde y cierre el archivo.


### Descargue FreeTouchDeck.ino y cárguelo en el ESP32

![FreeTouchDeck Screenshot 1](https://content.instructables.com/FTJ/G2GI/KHDEY5NN/FTJG2GIKHDEY5NN.png)

![FreeTouchDeck Screenshot 2](https://content.instructables.com/F10/4KJN/KMKLMKF7/F104KJNKMKLMKF7.png)

Herramienta de carga de datos de boceto ESP
FreeTouchDeck utiliza SPIFFS (memoria flash ESP32) para almacenar la configuración y las imágenes que se utilizan. Deberá cargarlos en el ESP32 antes de cargar el boceto en el ESP32. Para ello, necesitará la herramienta de carga de datos de boceto ESP32. Puedes descargarlo desde Github: "https://github.com/me-no-dev/arduino-esp32fs-plugin". Siga las instrucciones en Github para instalar la herramienta:

Descargue el archivo de herramientas de la [página de versiones](https://github.com/me-no-dev/arduino-esp32fs-plugin/releases/tag/1.0).
En el directorio del cuaderno de bocetos de Arduino, crea un directorio de herramientas si aún no existe.
Desempaqueta la herramienta en el directorio de herramientas (la ruta se verá como /Arduino/tools/ESP32FS/tool/esp32fs.jar).
Reinicie el IDE de Arduino.
(En MacOS, cree el directorio de herramientas en ~/Documents/Arduino/ y descomprima los archivos allí).

FreeTouchDeck.ino
En Github puedes encontrar el código fuente completo de FreeTouchDeck. Vaya al repositorio de Github de FreeTouchDeck y haga clic en "Código" y "Descargar .ZIP": https://github.com/DustinWatts/FreeTouchDeck

Extraiga y cambie el nombre de la carpeta extraída a "FreeTouchDeck". Abra el boceto de FreeTouchDeck.ino en el IDE de Arduino. Esto también abrirá algunos otros archivos de encabezado (.h). No es necesario que los toque (juego de palabras).

**¡Desde la versión 0.9.11 el siguiente paso ya no es necesario! Todavía puede editar esto si lo desea, pero si no edita la configuración antes de cargar, si inicia el configurador y no puede conectarse a un punto de acceso, iniciará uno. A continuación, puede entrar en el configurador y editar la configuración de wifi allí.**

Configura tu configuración de WiFi
Una vez que tenga abierto el boceto de FreeTouchDeck.ino, vaya a la carpeta en la que tiene el boceto de FreeTouchDeck.ino, abra "/data/config/wificonfig.json". Aquí es donde puede ingresar su SSID y contraseña de WiFi para que pueda conectarse a su FreeTouchDeck para configurarlo

cambie "YOUR_WIFI_SSID" al SSID WiFi al que desea que se conecte FreeTouchDeck.
cambie "YOUR_WIFI_PASSWORD" a la contraseña que utiliza la red WiFi.
Cargue la carpeta de datos
Antes de cargar la carpeta de datos en el ESP32, primero tendrá que seleccionar el esquema de partición correcto.

Vaya a Herramientas -> placa y seleccione ESP32 Dev Module.
Todavía en Herramientas, seleccione Esquema de partición. -> "Sin OTA (2MB APP/ 2MB SPIFFS)".
Conecte el ESP32.
Haga clic en Herramientas y seleccione "Carga de datos de ESP Sketch".
¡Consejo!: Si la carga de datos falla, lo más probable es que




### Impresión de un estuche (opcional)

![Impresión de un estuche](https://content.instructables.com/FXP/QLBF/KHXF399H/FXPQLBFKHXF399H.png?auto=webp&frame=1&width=1024&fit=bounds&md=MjAyMC0xMS0yNSAxMDowOTo1My4w)



Por supuesto, no es necesario, pero cuando haya construido su FreeTouchDeck, puede imprimir una carcasa para su FreeTouchDeck. Este diseño se ajustará a la pantalla y al ESP32 con o sin la PCB combinadora.

El estuche está diseñado para ser un ajuste a presión. Sin embargo, puede agregar un toque de pegamento CA (pegamento loco) para mantener la parte superior firmemente unida a la parte inferior.

Puedes encontrar el caso en Thingiverse: https://www.thingiverse.com/thing:4661069

Lo imprimí en PLA con una altura de capa de 0,2 mm. La parte superior no necesita soporte si la imprimes boca abajo. La parte inferior necesita un soporte mínimo si la imprimes con la abertura hacia abajo.

Si te gusta modificar las mayúsculas y minúsculas a tu gusto, puedes encontrar los archivos de Fusion 360 en Github: https://github.com/DustinWatts/FreeTouchDeck/tree/master/case/ESP32_TFT_Combiner_Case


### Primer arranque

![Primer arranque 1](https://content.instructables.com/FOU/24BK/KHKK5WYP/FOU24BKKHKK5WYP.png?auto=webp&frame=1&width=1024&height=1024&fit=bounds&md=MjAyMC0xMS0xNyAwMDowMToyMC4w)

![Primer arranque 2](https://content.instructables.com/FER/P0VO/KHDEY65C/FERP0VOKHDEY65C.png?auto=webp&frame=1&fit=bounds&md=MjAyMC0xMS0xMSAxMzowODoyMy4w)

![Primer arranque 3](https://content.instructables.com/F3B/743R/KHDEY65B/F3B743RKHDEY65B.jpg?auto=webp&frame=1&fit=bounds&md=MjAyMC0xMS0xMSAxMzowODoyMS4w)


Después de cargar el boceto y todos los archivos en el ESP, en el primer arranque se muestra una pantalla de calibración táctil. Esto es para que FreeTouchDeck sepa dónde están todas las esquinas y pueda determinar si un toque cae dentro de los límites de un botón.

Se guarda un archivo de calibración en el sistema de archivos ESP. Por lo tanto, si vuelve a cargar archivos en el ESP utilizando "ESP32 Sketch Data Upload", el archivo de calibración se elimina y se le presentará de nuevo la pantalla de calibración.

La pantalla de inicio tiene 6 botones. Todos estos son "botones de menú" en el sentido de que lo llevan a un menú subyacente. Estos botones tienen un color diferente al de los botones de función del menú. En la pantalla de inicio también encontrará un menú de "configuración". Esto te llevará a un menú donde puedes entrar en el configurador.

Una vez que se carga la pantalla de inicio, también se inicia BLE. Ahora puede conectarse con su ordenador al FreeTouchDeck. Es posible que deba actualizar la lista de dispositivos Bluetooth en su computadora. Después de ver "FreeTouchDeck", puede conectarse a él. Para probar si Bluetooth funciona correctamente, puede ir al menú "Música". Y presione "Silenciar" para ver si se establece una conexión BLE.


### Configura tu FreeTouchDeck

![Configura tu FreeTouchDeck 1](https://content.instructables.com/FRI/XVLM/KHKK5WYN/FRIXVLMKHKK5WYN.png?auto=webp&frame=1&width=1024&height=1024&fit=bounds&md=MjAyMC0xMS0xNyAwMDowMTowNi4w)

![Configura tu FreeTouchDeck 2](https://content.instructables.com/F1W/WVCZ/KHKK5WYO/F1WWVCZKHKK5WYO.png?auto=webp&frame=1&width=1024&height=1024&fit=bounds&md=MjAyMC0xMS0xNyAwMDowMToxMy4w)

![Configura tu FreeTouchDeck 3](https://content.instructables.com/FGE/W6OY/KJ5PQJ2X/FGEW6OYKJ5PQJ2X.png?auto=webp&frame=1&width=1024&fit=bounds&md=MjAyMC0xMi0yNiAwNjo1MTozOS4w)

Ahora puedes personalizar tu FreeTouchDeck. FreeTouchDeck aloja un sitio web en el propio ESP32 donde se pueden configurar los menús y los botones que tiene cada menú. También puede personalizar los colores y cargar sus propios logotipos.

Para iniciar el configurador. Toque el botón inferior derecho, vaya a la página "Configuración" y luego toque el botón "Wifi" en la parte superior izquierda. Una vez que se haya iniciado el configurador, conéctese a la red "wifi" que crea el ESP32 llamada "Freetouchdeck" desde aquí abre el navegador    web y escribe la url = freetouchdeck.local , para configurar. 


### 🔵 CARGAR EL SOFTWARE AUTOMATICAMENTE

### Usar el instalador web para instalar el firmware

![Instalador Web 1](https://content.instructables.com/FNB/7MDO/L252G6N6/FNB7MDOL252G6N6.png?auto=webp&frame=1&width=1024&height=1024&fit=bounds&md=MjAyMi0wNC0xOSAwMjoyOToxMi4w)

![Instalador Web 2](https://content.instructables.com/FUN/3FRK/L252G6T4/FUN3FRKL252G6T4.png?auto=webp&frame=1&width=1024&height=1024&fit=bounds&md=MjAyMi0wNC0xOSAwMjozNTo1NS4w)

![Instalador Web 3](https://content.instructables.com/F8G/RAG6/L252G6N5/F8GRAG6L252G6N5.png?auto=webp&frame=1&width=1024&height=1024&fit=bounds&md=MjAyMi0wNC0xOSAwMjoyOTowNy4w)

![Instalador Web 4](https://content.instructables.com/F2Q/VT6S/L252G6N4/F2QVT6SL252G6N4.png?auto=webp&frame=1&width=1024&height=1024&fit=bounds&md=MjAyMi0wNC0xOSAwMjoyOTowNS4w)


Recomiendo el instalador web, ya que le ahorrará tiempo y habrá menos posibilidades de que cometa un error.

Para que el instalador web funcione, deberá usar Chrome, Opera o Edge como navegador.

Ir a https://dustinwatts.github.io/install-freetouchdeck/
Seleccione la opción "ESP32 DevKitC"
Haga clic en "Conectar"
Aparecerá una ventana emergente que indica que install.freetouchdeck.com desea conectarse a un puerto serie. Conecte su FreetouchDeck recién hecho. Ahora aparece un nuevo puerto en la lista.

Seleccione este puerto y haga clic en "Conectar"
Después de que se conecte, haga clic en "Instalar FreeTouchDeck".
Un mensaje le indica la versión que está a punto de instalarse y que todos los datos se borrarán antes de que comience la nueva instalación. Esto está bien, de todos modos no hay nada importante en nuestro dispositivo.

Haga clic en "Instalar".
Tenga en cuenta que en algún momento puede parecer que la instalación se "cuelga". En realidad no, el porcentaje no se actualizará, pero el dispositivo realmente se está programando. ¡Así que no hay nada de qué preocuparse!

Después de un tiempo, la instalación estará terminada. Y en su FreeTouchDeck se le recibe con una pantalla de calibración (Vuelve al paso del "Primer arranque" y continua con la configuración del equipo desde ahi.

### Corrección de errores y consejos

- Si vas a empezar el proyecto haciendo las conexiones con la ayuda de la Protoboard ten en cuenta que puede dar fallos de mala conexión por lo que si al arrancar el programa la pantalla esta en blanco o apagada es muy probable que sea fallos de conexión , revisa las conexiones y a de ser posible usa solo cables "hembra - hembra" o suelda los componentes a una placa que esta en el apartado "Material y Componentes" o descarga y modifica el archivo de proteus "Taktil" con la placa que diseñamos para este proyecto (puedes modificarlo a gusto y generar los Gerber dentro del propio proteus) en  para conectar directamente la ESP32 a la pantalla TFT.

- Si vas a cargar el software desde "fretouch deck web installer" es muy importante que la pantalla tenga el controlador de pantalla ILI9488 y táctil XPT2046 , de ser diferentes puede o no funcionar el táctil o no verse nada por la pantalla.

- Si vas a cargar el proyecto de forma manual asegúrate de actualizar las librerias antes de cargar el software , no hacerlo puede dar fallos de compilación o funcionamiento.

- Para instalar la herramienta del paso "Descargue FreeTouchDeck.ino y cárguelo en el ESP32" usa una version de arduino ide mas antigua como la 1.8.16 ya que las versiones mas recientes no son compatibles con esta herramienta.