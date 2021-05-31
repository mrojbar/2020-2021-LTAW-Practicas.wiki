* [Archivos Práctica 2](https://github.com/mrojbar/2020-2021-LTAW-Practicas/tree/main/P2)

# Indice
* [Manual de usuario](#MU)
* [Documentación técnica](#DT)

<a name="MU"></a>
## Manual de usuario.
1. Descargar los archivos de la carpeta P2 (se pueden ignorar las carpetas).
2. Ir a la carpeta descargada y ejecutar el comando `node tienda.js` en la consola.
3. Dirigirse a la url: `localhost:9000` en un navegador.

La página principal contiene información sobre la tienda y se accede pinchando sobre la cabecera superior del título: BACK TO THE FUTURE o pinchando en el título de la barra: Productos. Para ir a la página de cada producto se usa la barra lateral izquierda, pinchando sobre cada una de las 3 imágenes de producto.

Se puede navegar como usuario registrado pinchando sobre el botón de LOGIN de arriba a la derecha. En la página de LOGIN se debe introducir el nombre de un usuario válido. Los usuarios válidos de la base de datos son: `pdr1010` y `billthebest7`. La página saluda al usuario si el login es correcto y este podrá volver a la página principal. El usuario se mantendrá logeado con ese nombre de usuario hasta que pulse el botón de LOGOUT, arriba a la derecha, en cuyo caso se mostrará un mensaje informativo y se podrá volver a la página principal.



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