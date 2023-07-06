![](https://github.com/AndresCuichanFlores/LTAW-Practicas/blob/aaa6e466c48aa4056d4a0cad6c0b07574047ce16/P3/wiki/practica3_fotoPrincipal.png)

# Documentación técnica

## Servidor web
Nuestro servidor web esta escrito en JavaScript. Hemos importado librerías para crear aplicaciones web (express) y para hacer la comunicación bidireccional del chat (socket.io). El servidor escucha en el puerto 9000 y se accede a la aplicación con la url http://localhost:9000/chat-page.html. Cualquier request que le llega al servidor este lo maneja a través de socket.

El funcionamiento es el siguiente:
1. Activamos el servidor con el comando `node chat-server.js`
2. Cuando nos registramos por primera vez el request llega al servidor del socket que nos agrega como usuarios conectados
3. Cuando un usuario envía un mensaje al servidor socket emite un mensaje de chat a todos los demás clientes conectados, excepto al cliente actual que envió el mensaje. Si el mensaje es un comando especial no hace falta emitir el mensaje a todos los clientes conectados solo al cliente que lo escribió.

## Páginas web
La páginas web que utilizamos están hechas principalmente con las librerías de Bootstrap, además de con html y css. Tenemos solo una página html que va incrementando el tamaño vertical del chat según envían mensajes los usuarios.

# Manual de usuario

**Página principal Popup Registro Nickname**
![](https://github.com/AndresCuichanFlores/LTAW-Practicas/blob/aaa6e466c48aa4056d4a0cad6c0b07574047ce16/P3/wiki/practica3_foto1.png)
**Página principal Chat. 1 Usuario conectado**
![](https://github.com/AndresCuichanFlores/LTAW-Practicas/blob/aaa6e466c48aa4056d4a0cad6c0b07574047ce16/P3/wiki/practica3_foto2.png)
**Página principal Chat. 2 Usuarios conectados**
![](https://github.com/AndresCuichanFlores/LTAW-Practicas/blob/aaa6e466c48aa4056d4a0cad6c0b07574047ce16/P3/wiki/practica3_foto3.png)
La página principal se puede acceder desde la siguiente url: [Página principal](http://localhost:9000/chat-page.html). En esta página podemos hacer lo siguiente:

* Cuando accedemos a la pagina principal en primer lugar se nos mostrara un popup pidiendo el nickname.
* Al registrarnos podemos ver la pagina principal del chat. Donde vamos a ver los mensajes que mandemos nosotros y los demás usuarios conectados al servidor. Deberíamos activar los altavoces porque en todos los mensajes que enviemos se reproducirá un sonido de envío.
* Si accedemos a la página principal en una nueva pestaña del navegador nos mostrara que un nuevo usuario se ha registrado. El servidor nos avisara del nuevo usuario con un mensaje pero además arriba a la derecha al lado de un circulo verde aparecerá el numero de usuarios conectados ahora mismo.

**Página principal Chat. Conversación entre los usuarios**
![](https://github.com/AndresCuichanFlores/LTAW-Practicas/blob/aaa6e466c48aa4056d4a0cad6c0b07574047ce16/P3/wiki/practica3_foto4.png)
**Página principal Chat. Comandos especiales**
![](https://github.com/AndresCuichanFlores/LTAW-Practicas/blob/aaa6e466c48aa4056d4a0cad6c0b07574047ce16/P3/wiki/practica3_foto5.png)
En esta página podemos hacer lo siguiente:

* Podemos ver una conversación normal entre 2 usuarios. No hay limite de usuarios conectados.
* Todos los comandos especiales son accesibles desde cualquier usuario conectado. Estos mensajes solo le llegaran al usuario que los envíe, a nadie más

