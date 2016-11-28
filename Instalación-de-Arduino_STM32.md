# Instalación de las librerías en Arduino IDE

- Requisito previo: Instalar Arduino IDE versión 1.6.9 o superior de [aquí](http://arduino.cc/en/Main/Software)

El primer paso para empezar a programar microcontroladores STM32 pasa por configurar el Arduino IDE para que entienda como compilar los sketches para esta nueva plataforma.

Para ello hay que instalar unas librerías *hardware* dentro del *Gestor de Tarjetas*.

## Instalar librerías de Arduino ZERO

- Herramientas -> Placa -> Gestor de tarjetas
- Deberás buscar *arduino zero* e instalar la librería ***Arduino SAMD Boards (32 bits ARM Cortex M0+)***

![](https://github.com/jaimelaborda/Arduino_STM32/blob/master/wiki_img/gestor_tarjetas.PNG)

Esto instalará el *toolchain* original de Arduino para micros de 32 bits basados en la arquitectura ARM.

## Descargar e instalar los paquetes de STM32duino

- Descargar paquetes necesarios desde el GitHub del autor *Roger Clark* [aquí](https://github.com/rogerclarkmelbourne/Arduino_STM32/archive/master.zip)

- Descomprimir el .zip y renombrar a *Arduino_STM32*. Quitar el *-master*

- Copiar la carpeta *Arduino_STM* en *Documents/Arduino/hardware* (Nota: Si la carpeta *hardware* no existe dentro de *Arduino*, crearla).

- Reiniciar Arduino para observar los cambios

Una vez seguidos los pasos anteriores se deberá haber asociado varias nuevas placas dentro del menu de *Herramientas*.

En este tutorial trabajaremos con la *STM32F1C3 genérica*

## Instalar los drivers USB DFU

Para poder trabajar con la placa de desarrollo *STM32F1C3 genérica* y poder cargarle nuestros sketches debemos instalar los drivers USB-DFU.

Los microcrontroladores STM32 que son compatibles con USB tiene un modo de programación llamado USB-DFU *(Universa Serial Bus Device Firmware Upgrade protocol)*, es decir, una manera de cargar *firmware* directamente a través del protocolo USB, sin necesidad de usar un conversor *USB to Serial* como estamos acostumbrados en las placas Arduino.

La placa que nos atañe en este tutorial, es compatible con dicho protocolo, y lo utilizaremos cargandole un *Bootloader* para poder subir sketches con Arduino IDE directamente con la conexión USB.

- Para instalar los drivers en Windows, tan solo hay que ejecutar el archivo *install_drivers.bat* que se encuentra en la carpeta descargada anteriormente (*Documents\Arduino\hardware\Arduino_STM32\drivers\win\install_drivers.bat*)

## Cargar sketch con Arduino IDE

![](https://github.com/jaimelaborda/Arduino_STM32/blob/master/wiki_img/stm32f103c_board.jpg)

Una vez instalado todo lo anterior, estamos preparados para cargar un sketch en Arduino IDE. En este tutorial se describe la manera de hacerlo para una placa *STM32F103C* genérica como la de la imagen, que se puede encontrar a precios irrisorios en tu tienda china favorita. Para más información sobre otra placa consultar la [Wiki original](https://github.com/rogerclarkmelbourne/Arduino_STM32/wiki).


- En el menu Herramientas, seleccionar la Placa *Generic STM32F103C* 
- Selecciona tu modelo 64kB o 128kB de ROM. Esto lo puedes consultar buscando el [datasheet](http://www.st.com/content/ccc/resource/technical/document/datasheet/33/d4/6f/1d/df/0b/4c/6d/CD00161566.pdf/files/CD00161566.pdf/jcr:content/translations/en.CD00161566.pdf) de tu chip en concreto.

> Nota: El STM32F103C**8xx** corresponde a la versión de 64KB, mientras que el STM32F103C**Bxx** corresponde a la versión de 128KB. Lo más probable es que tu placa sea de 64KB.

- Como *Upload Method* selecciona STM32duino Bootloader* si lo vas a programar mediante USB-DFU como describe el manual. Para ello deberás haber cargado previamente el Bootloader de STM32duino para tu placa ya que por defecto no viene con el bootloader instalado. En [esta página de la Wiki](link) se describe como instalar el bootloader para la STM32F103C generic.

> Nota: Adicionalmente, esta placa se puede programar mediante un convertidor USB-Serie para grabar los sketches en flash o incluso con el programador propietario de STM, el ST-Link. (Existen versiones compatibles ~~copias chinas~~ muy baratas por Internet). Consulta la página donde se describen [otros métodos de programación](link).

- El puerto COM se crea virtualmente al instalar el bootloader y no debe ser modificado.

Con todo esto deberías estar listo para cargar tus programas desde Arduino IDE. ¡Prueba a cargar un *Hola mundo*!

- Video de instalación (inglés): [https://www.youtube.com/watch?v=-zwGnytGT8M](https://www.youtube.com/watch?v=-zwGnytGT8M)