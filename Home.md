# Introducción
El presente repositorio nace como trabajo para el curso 4662 Automatización y control de procesos de la universidad de la sabana. El mismo tiene como objetivo reforzar conocimientos básicos en prototipado IOT y control en capas a través de la implementación de un controlador de 2 capas con los siguientes requerimientos:
* Una configuración maestro-esclavo a través de [I2c](https://docs.arduino.cc/learn/communication/wire/).
* El esclavo debe mandar de forma periódica la información capturada por un sensor analógico (como un TMP36 o una fotorresistencia).
* El maestro debe encender un actuador LED en caso de que se supere cierto umbral y activar una alerta.
Adicionalmente se deben mostrar la temperatura actual y las alertas en tiempo real a través de _ThingSpeak_ junto a un histórico de datos.

