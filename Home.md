# Introducción
El presente repositorio nace como trabajo para el curso 4662 Automatización y control de procesos de la universidad de la sabana. El mismo tiene como objetivo reforzar conocimientos básicos en prototipado IOT y control en capas a través de la implementación de un controlador de 2 capas con los siguientes requerimientos:
* Una configuración maestro-esclavo a través de [I2c](https://docs.arduino.cc/learn/communication/wire/).
* El esclavo debe mandar de forma periódica la información capturada por un sensor analógico (como un TMP36 o una fotorresistencia).
* El maestro debe encender un actuador LED en caso de que se supere cierto umbral (30 lúmenes) y activar una alerta.
Adicionalmente se deben mostrar la temperatura actual y las alertas en tiempo real a través de _ThingSpeak_ junto a un histórico de datos.
# Planificación y recolección de información
Se hizo el siguiente diagrama de actividades con el fin de estructurar el programa y obtener mayor entendimiento del problema.

![Diagrama de actividad](https://github.com/Nicolasgosu/Two-levels-controller---IoT-Ecosystem/assets/71670329/074eb8b3-2fe4-4fc5-954c-be13da9f3bcc)

La conexión a _ThingSpeak_ se puede hacer directamente a un microcontrolador en caso de que este tenga la capacidad de conectarse a la red como es el caso del ESP 32, Sin embargo, los microcontroladores Arduino uno de los que se dispone no tienen dicha capacidad por lo que para este caso es necesario conectarlos a un pc con capacidad de conectarse a la red.
Con esto claro se procede a buscar información sobre cómo realizar la conexión encontrando en la web un [tutorial](http://www.kio4.com/arduino/30C_conectar_arduinos_i2c.htm) por Juan Antonio Villalpando y otro de [Programarfacil](https://programarfacil.com/blog/conectar-dos-arduinos-i2c/) además de la documentación de las librerías [wire.h](https://www.arduino.cc/reference/en/language/functions/communication/wire/) para arduino y [thingspeak](https://thingspeak.readthedocs.io/en/latest/) para Python.

# Implementación
Con toda la información y planeación necesaria Se procede con el ensamblaje del siguiente prototipo:

![placeholder circuito](https://github.com/Nicolasgosu/Two-levels-controller---IoT-Ecosystem/assets/71670329/a3bfb0f8-ea82-45b3-b288-bda18ad917f4)

en adición se escribe código para el [computador](https://github.com/Nicolasgosu/Two-levels-controller---IoT-Ecosystem/blob/main/Taller.py), el [arduino maestro](https://github.com/Nicolasgosu/Two-levels-controller---IoT-Ecosystem/blob/main/Codigo_maestro.ino) y el [arduino esclavo](https://github.com/Nicolasgosu/Two-levels-controller---IoT-Ecosystem/blob/main/Codigo_esclavo.ino)

## PC

El código hecho para PC utiliza la librería serial para recibir datos del maestro y la librería teamspeak para enviar dichos datos a la plataforma _TamSpeak_.

## Maestro

El código del maestro usa la librería whire.h para pedir y recibir datos del esclavo y un if para decidir si prende o no el LED y la librería serial para comunicarse a través del cable serial con el PC.

## Esclavo

El código del esclavo usa whire.h para recibir órdenes del maestro y la librería serial para enviar los datos.

# Prueba de funcionamiento en video

[![Captura de pantalla 2024-05-03 190425](https://github.com/Nicolasgosu/Two-levels-controller---IoT-Ecosystem/assets/71670329/6a8d69f1-da1f-48bb-ad61-486b5ec29895)](https://youtu.be/qg60HalDLMc)

# Referencias
1. Arduino. “Wire”. arduino.cc. [En línea]. Disponible: https://docs.arduino.cc/learn/communication/wire/
1. J. A. Villalpando. “Conectar dos arduinos. bus I2C. pulsadores y LED.” App inventor. Basic4Android. B4A. Estación meteorológica. Elastix. PHP MySQL. [En línea]. Disponible: http://www.kio4.com/arduino/30C_conectar_arduinos_i2c.htm
1. L. del Valle Hernández. “I2C cómo conectar dos Arduino mediante este protocolo”. Programarfacil Arduino y Home Assistant. [En línea]. Disponible: https://programarfacil.com/blog/conectar-dos-arduinos-i2c/
1. ThingSpeak. “Python binding for ThingSpeak API — thingspeak 1.0.0 documentation”. Python binding for ThingSpeak API — thingspeak 1.0.0 documentation. [En línea]. Disponible: https://thingspeak.readthedocs.io/en/latest/