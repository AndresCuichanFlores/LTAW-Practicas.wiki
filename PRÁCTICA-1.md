![](https://github.com/AndresCuichanFlores/LTAW-Practicas/blob/569a5ae1a891727c2e24d7b1fa7df6fa1054969d/P1/wiki/fotoPrincipalPractica1.png)

# Documentación técnica

## Servidor web
Nuestro servidor web esta escrito en JavaScript. Hemos importado librerías para crear el servidor (http) y para leer archivos (fs). El servidor escucha en el puerto 9000 y con el origen de url http://localhost:9000. Cualquier request que le llega al servidor este lo maneja a través de su función callback.

El funcionamiento es el siguiente:
1. Activamos el servidor con el comando `node tienda.js`
2. Cualquier request lo recibe el servidor
3. Lee el recurso del request 
4. Envía un response con el recurso leído.

Si accedemos a una página el cual no podamos leer su archivo aparecerá un página de error con un 404.

## Páginas web
Las páginas web que utilizamos están hechas con html y css. Tenemos 4 páginas html con sus correspondientes css excepto la página de error. La página principal tiene un JavaScript integrado en el html que hace cambiar la foto principal cada 5 segundos.

# Manual de usuario

**Página principal arriba**
![](https://github.com/AndresCuichanFlores/LTAW-Practicas/blob/569a5ae1a891727c2e24d7b1fa7df6fa1054969d/P1/wiki/practica1_foto1.png)
**Página principal abajo**
![](https://github.com/AndresCuichanFlores/LTAW-Practicas/blob/569a5ae1a891727c2e24d7b1fa7df6fa1054969d/P1/wiki/practica1_foto2.png)

La página principal se puede acceder desde la siguiente url: [Página principal](http://localhost:9000/tiendaonline.html). En esta página podemos hacer lo siguiente:

* Podemos apreciar que cada 5 segundos la foto principal se cambia.
* Podemos ir a la paginas web de Corea, Japon y China desde el menú principal que siempre permanece arriba aunque hagas scroll.
* Haciendo click en el logo de la empresa y en Home podemos actualizar la página principal.
* Podemos ir a la paginas web de Corea, Japon y China desde las viñetas de abajo. Cuando acercas el ratón se puede apreciar un zoom a la imagen.
* Podemos ir a las redes sociales de la empresa imaginaria.

**Página Corea**
![](https://github.com/AndresCuichanFlores/LTAW-Practicas/blob/569a5ae1a891727c2e24d7b1fa7df6fa1054969d/P1/wiki/practica1_foto3.png)
En esta página podemos hacer lo siguiente:

* Podemos apreciar el mapa completo de Corea del Sur a la izquierda. 
* A la derecha están los viajes a diferentes ciudades de Corea del sur que podemos comprar. En está práctica los botones están desactivados
* Permanece el menú principal desde el cual podemos viajar a las diferentes paginas de Corea, Japon, China y Home
* También permanece la caja de ayuda al final de la página

**Página Japon**
![](https://github.com/AndresCuichanFlores/LTAW-Practicas/blob/569a5ae1a891727c2e24d7b1fa7df6fa1054969d/P1/wiki/practica1_foto4.png)
En esta página podemos hacer lo siguiente:

* Podemos apreciar el mapa completo de Japon a la derecha. 
* A la izquierda están los viajes a diferentes ciudades de Japon que podemos comprar. En está práctica los botones están desactivados
* Permanece el menú principal desde el cual podemos viajar a las diferentes paginas de Corea, Japon, China y Home
* También permanece la caja de ayuda al final de la página

**Página China**
![](https://github.com/AndresCuichanFlores/LTAW-Practicas/blob/569a5ae1a891727c2e24d7b1fa7df6fa1054969d/P1/wiki/practica1_foto5.png)
En esta página podemos hacer lo siguiente:

* Podemos apreciar el mapa completo de Chinaa la izquierda. 
* A la derecha están los viajes a diferentes ciudades de China que podemos comprar. En está práctica los botones están desactivados
* Permanece el menú principal desde el cual podemos viajar a las diferentes paginas de Corea, Japon, China y Home
* También permanece la caja de ayuda al final de la página
