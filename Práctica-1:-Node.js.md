* [Archivos Práctica 1](https://github.com/mrojbar/2020-2021-LTAW-Practicas/tree/main/P1)

# Indice
* [Manual de usuario](#MU)
* [Documentación técnica](#DT)

<a name="MU"></a>
## Manual de usuario.
1. Descargar los archivos de la carpeta P1 (se puede ignorar la carpeta de ejemplos).
2. Ir a la carpeta descargada y ejecutar el comando `node tienda.js` en la consola.
3. Dirigirse a la url: `localhost:9000` en un navegador.

La página principal contiene información sobre la tienda. Para ir a la página de cada producto se usa la barra lateral izquierda, pinchando sobre cada una de las 3 imágenes de producto. 

Para volver a la página principal desde la página de cada producto se pincha sobre el título de PRODUCTOS en la barra. Adicionalmente, se puede ir a la página de cada producto desde la de otro producto sin tener que volver a la página principal, usando la barra lateral.

<a name="DT"></a>
## Documentación técnica.

### Back end.

El back end consta de un servidor Node.js contenido en el fichero `tienda.js` que atiende las peticiones de los clientes de forma asíncrona mediante los módulos http, fs y url y permanece a la escucha.
Primero se obtiene la url de la petición, se comprueba si el recurso pedido es un fichero o un archivo (con una extensión) y se genera un mime adecuado para el navegador. 

Se comprueba si el recurso pedido se encuentra en un fichero distinto al fichero raíz contando los slashes. Si el recurso está en el fichero raíz y además no se especifica archivo, se devuelve el fichero por defecto index.html

Por último se lee el recurso pedido y se devuelve con una cabecera de 200, 404 en caso de que no se encontrara.

El servidor genera un mensaje en la consola por cada petición y cada respuesta generada con los campos más importantes para facilitar la depuración.

### Front end.

El front end consta de los archivos html, imagen, fuente y estilo necesarios. Todos los html comparten un mismo fichero de estilo.