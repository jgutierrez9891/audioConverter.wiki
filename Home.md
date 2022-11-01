# Descripción
audioConverter es una solución construida en Python que permite a los usuarios solicitar la conversión de archivos multimedia de audio entre formatos mp3, ogg y wav La aplicación permite a los usuarios realizar el proceso de registro, para luego autenticarse y obtener un token que debe ser usado para poder acceder a los diferentes recursos que le permiten solicitar la conversión de sus archivos a diferentes formatos. audioConverter usa tecnología Flask para los API REST, base de datos Postgresql. Para el procesamiento de los archivos a convertir se construyó una solución asíncrona que recibe las solicitudes de conversión en una cola rabbitMQ; un componente converter se suscribe a ella para realizar el procesamiento de cada uno de los archivos usando la biblioteca PyDub (usa la librería ffMPEg del sistema operativo), se envía una notificación de correo usando la biblioteca yagmail al usuario que solicitó la conversión indicando que su archivo esta listo y finalmente actualiza el registro de tarea de conversión en la base de datos.

En este espacio se encuentra la documentación relacionada a la primera entrega:

# Documentación de arquitectura de la aplicación
## Proyecto 1 entrega 1 - Arquitectura, conclusiones y consideraciones.pdf
### Link: 
[Documento](https://github.com/jgutierrez9891/audioConverter/blob/develop/Proyecto%201%20entrega%201%20-%20Arquitectura%2C%20conclusiones%20y%20consideraciones.pdf)

## Documentacion para la ejecucion del proyecto (Readme del proyecto)
### Link:
[Readme](https://github.com/jgutierrez9891/audioConverter/blob/main/README.md)

# Documentación de pruebas
## Escenario y Pruebas de stress API Rest y Batch
### Link:
[Documento](https://github.com/jgutierrez9891/audioConverter/blob/develop/Escenario%20y%20Pruebas%20de%20Estr%C3%A9s%20API%20REST%20y%20Batch.pdf)

## Plan de pruebas
### Link:
[Documento](https://github.com/jgutierrez9891/audioConverter/blob/develop/Plan%20de%20pruebas.pdf)

# Video de sustentación de la entrega
### Entrega 1:
[Video](https://uniandes-my.sharepoint.com/personal/d_chala_uniandes_edu_co/_layouts/15/stream.aspx?id=%2Fpersonal%2Fd%5Fchala%5Funiandes%5Fedu%5Fco%2FDocuments%2FGrabaciones%2FReuni%C3%B3n%20de%20sustentaci%C3%B3n%20%2D%20Entrega%201%2D20221024%5F192327%2DGrabaci%C3%B3n%20de%20la%20reuni%C3%B3n%2Emp4&ga=1)

### Entrega 2:
[Video](https://uniandes-my.sharepoint.com/:v:/r/personal/je_suarezg1_uniandes_edu_co/Documents/Grabaciones/Llamada%20con%20Carlos%20y%202%20más-20221031_220922-Grabación%20de%20la%20reunión.mp4?csf=1&web=1&e=kWtUWP)