Se necesita desarrollar una aplicación web que permita la interacción de un servicio de almacenamiento de información con un servicio de compresión aplicado a estos mismos datos.

Donde se necesita una implementar: una aplicación web que interactúa con servicios, un servicio para la aplicación de algoritmos de compresión, un servicio para el almacenamiento de información, la solución de un problema a partir de un diseño OOP y patrones de diseño en la solución de un problema.

En esta aplicación se utilizarán las siguientes tecnologías: Docker, Microservices, Docker Compose.

El fluyo de dicha aplicación es que el cliente entra a una aplicación desarrollada en Reactjs que está en un servidor de Apache que está en un Docker Container. El cliente se encontrará con una ventana de autenticación donde debe ingresar un user y un passward que será verificado con usuarios y contraseñas en un documento que estará en otro Docker Container que tendrá un servidor en Node.js. 

Despúes de ser autenticado se controlara una base de datos en MySQL, que estará en un Docker Container, corriendo la instancia de un servidor de MySQL, a la cual las peticiones llegan por medio de un api que corre en un Docker Container. 