# Descripción
audioConverter es una solución construida en Python que permite a los usuarios solicitar la conversión de archivos multimedia de audio entre formatos mp3, ogg y wav La aplicación permite a los usuarios realizar el proceso de registro, para luego autenticarse y obtener un token que debe ser usado para poder acceder a los diferentes recursos que le permiten solicitar la conversión de sus archivos a diferentes formatos. audioConverter usa tecnología Flask para los API REST, base de datos Postgresql. Para el procesamiento de los archivos a convertir se construyó una solución asíncrona que recibe las solicitudes de conversión en una cola rabbitMQ; un componente converter se suscribe a ella para realizar el procesamiento de cada uno de los archivos usando la biblioteca PyDub (usa la librería ffMPEg del sistema operativo), se envía una notificación de correo usando la biblioteca yagmail al usuario que solicitó la conversión indicando que su archivo esta listo y finalmente actualiza el registro de tarea de conversión en la base de datos.

En este espacio se encuentra la documentación relacionada a la primera entrega:

* Documentación de arquitectura de la aplicación
> Proyecto 1 entrega 1 - Arquitectura, conclusiones y consideraciones.pdf

* Documentación de pruebas
> Escenario y Pruebas de stress API Rest y Batch
> Plan de pruebas

* Video de sustentación de la entrega
