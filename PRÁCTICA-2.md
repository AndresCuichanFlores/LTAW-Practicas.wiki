![](https://github.com/AndresCuichanFlores/LTAW-Practicas/blob/9b0552389977cb3164ca376badd23d67bc2bc680/P2/wiki/practica2_fotoPrincipal.png)

# Documentación técnica

## Servidor web
Nuestro servidor web esta escrito en JavaScript. Hemos importado librerías para crear el servidor (http) y para leer archivos (fs). El servidor escucha en el puerto 9000 y con el origen de url http://localhost:9000. Cualquier request que le llega al servidor este lo maneja a través de su función callback.

* Los formularios de Login y de Compra son endpoints de get con parametros para poder utilizarlos en el servidor y utilizarlos con la base datos para iniciar seion o actualizar el JSON
* Todos los productos de viaje que se pueden comprar en las páginas de Corea, Japon y China son formularios con un endpoint igual /productos. Lo único que cambia es el valor del parametro así el servidor puede diferenciarlos y agregarlos luego a la lista de compra que aparece en la página de Shop.
* La base de datos se accede desde el JSON creado de forma manual.

## Páginas web
Las páginas web que utilizamos están hechas con html y css. Tenemos 4 páginas html con sus correspondientes css excepto la página de error. La página principal y la página de shop tienen un javascript individual.

# Manual de usuario

**Página principal arriba**
![](https://github.com/AndresCuichanFlores/LTAW-Practicas/blob/9b0552389977cb3164ca376badd23d67bc2bc680/P2/wiki/practica2_foto1.png)
**Página principal abajo**
![](https://github.com/AndresCuichanFlores/LTAW-Practicas/blob/9b0552389977cb3164ca376badd23d67bc2bc680/P2/wiki/practica2_foto2.png)
**Página principal con Popup login**
![](https://github.com/AndresCuichanFlores/LTAW-Practicas/blob/9b0552389977cb3164ca376badd23d67bc2bc680/P2/wiki/practica2_foto3.png)
**Página principal con inicio de sesión de un usuario registrado**
![](https://github.com/AndresCuichanFlores/LTAW-Practicas/blob/9b0552389977cb3164ca376badd23d67bc2bc680/P2/wiki/practica2_foto4.png)
La página principal se puede acceder desde la siguiente url: [Página principal](http://localhost:9000/tiendaonline.html). En esta página podemos hacer lo siguiente:

* Las páginas web de Corea, Japon, China y Shop están desactivadas desde el menú principal, que siempre permanece arriba aunque hagas scroll. Solo se pueden activar cuando se haga login con un usuario registrado.
* En esta práctica aparece un nuevo item del menú, Login. Si hacemos click tenemos que escribir el email y contraseña de un usuario que ya haya sido previamente registrado en el JSON. Si fallamos el login nos permite intentarlo otra vez hasta que el login se haga satisfactoriamente. Una vez logeado el item del menú, Login se cambia al nombre de usuario registrado.
* Haciendo click en el logo de la empresa y en Home podemos actualizar la página principal.
* Podemos ir a la paginas web de wikipedia de Corea, Japon y China desde las viñetas de abajo. Cuando acercas el ratón se puede apreciar un zoom a la imagen.
* Podemos ir a las redes sociales de la empresa imaginaria.

**Página de la lista de compra vacía**
![](https://github.com/AndresCuichanFlores/LTAW-Practicas/blob/9b0552389977cb3164ca376badd23d67bc2bc680/P2/wiki/practica2_foto5.png)
En esta página podemos hacer lo siguiente:

*Esta es nueva página donde podemos ver la lista de la compra que llevamos comprada sin pagar todavía. En este caso la lista de compra esta vacía. Todavía no hay viajes pendientes de comprar.

**Página de la lista de compra con algunos viajes**
![](https://github.com/AndresCuichanFlores/LTAW-Practicas/blob/9b0552389977cb3164ca376badd23d67bc2bc680/P2/wiki/practica2_foto6.png)
En esta página podemos hacer lo siguiente:

* Esta es nueva página donde podemos ver la lista de la compra que llevamos comprada sin pagar todavía. En este caso la lista de compra si que tiene algunos viajes pendientes de pagar. Para poder comprar viajes podemos irnos a una de las páginas de Corea, Japon o China y darle al boton de comprar. Una vez hecho click aparecerá en la lista de compra un nuevo item. No sé puede repetir ciudad cuando se compra. 

**Página de la lista de compra con Popup de finalizar compra**
![](https://github.com/AndresCuichanFlores/LTAW-Practicas/blob/9b0552389977cb3164ca376badd23d67bc2bc680/P2/wiki/practica2_foto7.png)
**Página de la lista de compra con Popup de compra finalizada con éxito**
![](https://github.com/AndresCuichanFlores/LTAW-Practicas/blob/9b0552389977cb3164ca376badd23d67bc2bc680/P2/wiki/practica2_foto8.png)
En esta página podemos hacer lo siguiente:

* En este caso la lista de compra si que tiene algunos viajes pendientes de pagar. Ahora le damos al botín de finalizar compra para poder pagar los viajes pendientes. Aparecerá un popup de Compra donde tenemos que escribir la dirección de envío del jet y una tarjeta de crédito para hacer el cobro imaginario. También, podemos ver en el popup de compra una lista rápida de todos los viajes que vamos a pagar con su precio individual y el total de todos los viajes.
* El siguiente paso sera hacer click en el botón de pagar donde el servidor recogerá todos estos datos y actualizara su base datos para incluir este nuevo pedido de viajes. Si todo ha ido bien aparecerá otro popup con el mensaje de éxito con su compra.