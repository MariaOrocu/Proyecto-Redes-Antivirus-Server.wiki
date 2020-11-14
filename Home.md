### Descripcion

 Elaborar un software de antivirus utilizando el lenguaje Python, el cual cuenta con una base de datos con las firmas de archivos (hash )que han sido registrados y detectados como peligrosos, de manera que se revisa cada patrón de archivos y se verifica si se encuentra anteriormente registrado como potencial peligro para el sistema, si un archivo llega a coincidir con los datos, se mueven a la zona de cuarentena para resguardar otros archivos del sistema ante una posible amenaza.
 El escaneo de archivos se realiza de forma automática y en tiempo real, de este modo escanea los archivos en el momento en que se reciben, además de esto se cuentan con escaneos programados o de forma manual.
 
El servidor debe contar con una base de datos con las firmas de los archivos que han sido registrados como peligrosos y estará a la espera de peticiones. También se debe mantener registrados los clientes activos y los archivos que cada uno de estos clientes ha detectado peligrosos. Funcionará de manera centralizada. 

## Objetivos

* Crear una base de datos que cuente con las firmas de archivos marcados como peligrosos logrando con ello comparar firmas de futuros archivos que puedan estar contaminados.
*  Utilizar el algoritmo md5 en el lenguaje python por medio de su librería haslib para calcular las firmas de archivos.
* Permitir que el cliente se conecte al servidor por medio de la interfaz del lenguaje python para tener con ello la base de datos con sus respectivas firmas y poder realizar nuevos registros.
