
![Stream Deck](https://content.instructables.com/F4A/XSQK/KHRPDI3V/F4AXSQKKHRPDI3V.jpg?auto=webp&frame=1&width=1024&height=1024&fit=bounds&md=MjAyMC0xMS0yMiAwMDo1MzozNS4w)

## 🔵Descripción del Proyecto

Este proyecto tiene como objetivo desarrollar un **Stream Deck** basado en **ESP32** con conectividad **Bluetooth** y una pantalla **TFT táctil**. Permitirá la configuración de botones macro personalizados para facilitar tareas en el ordenador.



## 🔵Introducción

Estamos acabando nuestro segundo año de la FP superior "Mantenimiento Electrónico" y nos han encargado como proyecto final crear 2 prototipos de Streamdeck. Uno funciona con botones y el otro funciona con una pantalla TFT táctil de 3.5 pulgadas, si han leído el titulo sabrán que este apartado hablara de como crear la versión táctil la cual se puede hacer de 2 maneras ; de forma manual y de forma automática , si decides hacerlo de forma automática que es mas fácil lee el tutorial a partir del apartado "Forma Automática" pero si Heres un friki de la programación puedes hacerlo de la forma manual la cual da mas posibilidades a la hora de modificar el programa a vuestro gusto , sin mas que decir primero hablare de la forma manual.
 
### ¿Qué es este proyecto?
Un dispositivo programable que permite automatizar funciones en el ordenador mediante botones táctiles.

### ¿Para qué sirve?
Ideal para streamers, creadores de contenido y usuarios que requieren accesos directos configurables.

### Componentes principales

- ESP32_WROOM - [Amazon](https://www.amazon.com/Espressif-ESP32-DevKitC-VE-Development-Board/dp/B087TNPQCV?keywords=esp32%2Bdevkitc&qid=1663419404&sr=8-4&linkCode=sl1&tag=dustinwatts-20&linkId=a327b89681f8809ef0add665b971fd1a&language=en_US&ref_=as_li_ss_tl&th=1)

- Pantalla TFT táctil de 3.5 pulgadas - [Amazon](https://www.amazon.com/Fafeicy-Display-Peripheral-Interface-ILI9488/dp/B08CN6M9VC?&linkCode=sl1&tag=dustinwatts-20&linkId=ecef8f4fe4bf790a96cec93de30ac51c&language=en_US&ref_=as_li_ss_tl)



## Materiales y Hardware

### Lista de componentes
- ESP32
- Pantalla TFT táctil 3.5”
- Cacle micro USB a USB A
- cables de Arduino 
- Protoboard

- PCB (opcional) - [PCB Dustin Watts](https://github.com/DustinWatts/ESP32_TFT_Combiner)




### Esquemáticos y diagramas de conexión
_(Por agregar)_

## Instalación del Software

### Cómo instalar el código en el ESP32
1. Descargar e instalar **Arduino IDE**.
2. Agregar soporte para **ESP32** en el gestor de tarjetas.
3. Cargar el código en el ESP32.

### Bibliotecas necesarias
- Adafruit GFX
- Adafruit TFTLCD
- BluetoothSerial

### Enlace al código fuente
[Repositorio en GitHub](https://github.com/tu-repo)

## Uso y Configuración

### Cómo emparejar el Bluetooth
1. Encender el dispositivo.
2. Buscar el nombre en dispositivos Bluetooth.
3. Conectar y probar.

### Cómo programar las teclas macro
1. Acceder al software de configuración.
2. Asignar funciones a cada botón.
3. Guardar y probar.

## Solución de Problemas

### Errores comunes y cómo solucionarlos
- **No se conecta el Bluetooth** → Reiniciar el dispositivo y verificar compatibilidad.
- **Pantalla no responde** → Verificar conexiones y soldaduras.

## Mejoras y Personalización

### Ideas para modificar el código
- Agregar más botones virtuales.
- Implementar nuevos efectos visuales en la pantalla.

### Agregar más funciones
- Compatibilidad con teclas multimedia.
- Integración con APIs externas.