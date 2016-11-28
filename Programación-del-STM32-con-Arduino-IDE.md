En esta página se describen varias formas o métodos para programar el micro STM32F103C genérico con Arduino IDE tras haber instalado previamente las librerías de STM32. Ver [*Instalación de Arduino_STM32*](https://github.com/jaimelaborda/Arduino_STM32/wiki/Instalaci%C3%B3n-de-Arduino_STM32) para más información.

## Programación a través de convertidor USB-Serial
El primer método de programación, y con el que estarán más familiarizados los usuarios de Arduino, pasa por utilizar un chip que hace la conversión USB a USART. Este chip puede venir integrado en la placa de desarrollo, como es el caso de *Arduino UNO*, *Arduino NANO*, etc... 

Pero si nuestra placa no incluye un convertidor serie, como la *STM32F103C genérica* lo podemos encontrar en *Módulos USB to Serial* que conectaremos mediante cables a nuestra placa. Esto se asemeja a la programación de los *Arduino Micro* que tampoco disponen dicho convertidor USB-Serie.

Estos módulos convertidores pueden incluir un chip FTDI o la versión ~~china~~ de bajo coste CH340, que es la que usaré en este caso.

### Conexión del USB to TTL module

![](https://github.com/jaimelaborda/Arduino_STM32/blob/master/wiki_img/usb_ttl_600px.jpg)

- En el adaptador usado en la imagen las conexiones RX y TX ya vienen cruzadas.

> Nota: Es posible que si usas un adaptador distinto las conexiones de TX y RX NO estén cruzadas y tengas que cambiarlas. RX del STM32 debe ir al TX del modulo y viceversa. Si te diera un error al subir el sketch dale la vuelta al PA9 y PA10.