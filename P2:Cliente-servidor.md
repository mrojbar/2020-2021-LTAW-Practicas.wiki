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

Si el usuario está logeado se podrá usar el carrito de la tienda para añadir objetos. Para acceder a la información del carrito se accede a la página de checkout pinchando sobre el botón CHECKOUT de arriba a la derecha. En esta página se nos informa de nuestros productos añadidos en la barra lateral izquierda. Si no tenemos productos añadidos los podemos añadir desde la página de cada producto, pinchando sobre el botón de COMPRAR.

Una vez queramos formalizar la compra, en la página de checkout introducimos los datos de dirección de envío y de tarjeta de crédito. Los datos de la compra se guardarán en la base de datos y el carrito se vaciará.

Si queremos buscar un producto concreto lo podemos hacer desde la página principal, escribiendo sobre la barra de búsqueda. Si nuestro producto buscado (Gorra, Zapatillas, Hoverboard) coincide con al menos los 3 primeros caracteres se generará un texto enlazado con el nombre del producto. Si se pincha sobre el texto este nos llevará a la página del producto.

A modo de puerta trasera se puede acceder directamente a un JSON generado al vuelo con un listado de los productos de la tienda mediante la url: `http://localhost:9000/productos`

<a name="DT"></a>
## Documentación técnica.

### Back end.

El back end consta de un servidor Node.js contenido en el fichero `tienda.js` que atiende las peticiones de los clientes de forma asíncrona mediante los módulos http, fs y url y permanece a la escucha, como en la práctica 1, pero con funcionalidades adicionales:

Para la gestión persistente de los datos se utiliza en el lado del servidor un fichero tienda.json con los datos de los Clientes, los Productos, y los Pedidos. El fichero json se carga en el inicio como un objeto javascript para su posterior lectura y modificación. Una vez modificado, se vuelve a convertir a json y se sobreescribe el archivo tienda.json original.

Cada página html de la tienda se carga como una constante para permitir ser devuelta con contenidos generados "al vuelo".

Una vez el servidor se pone a la escucha se atiende a dos tipos de petición según el recurso. 
* Si el recurso es un directorio, dependiendo de la petición, se devolverá un archivo constante html con campos modificados o un JSON.
* Si el recurso es un archivo con extensión, se buscará el archivo en la carpeta principal.
* Si el recurso pedido no se encuentra se devolverá una página 404 en html desde la que se puede volver a la página principal.

Para la gestión de usuarios y carrito se leen las cookies directamente de cada petición y se escriben en la cabecera antes de ser enviada la respuesta al cliente. Para el carrito, cada producto se añade en una cookie el nombre del producto separado por dos puntos `:` de forma que al leer la cookie se guarda la cadena, se parsea en un array separándo cada producto, y se cuentan los repetidos, obteniendo así las cantidades. Estos datos se convierten a json para el menú de checkout y el checkout final.
Los usuarios usan una cookie individual de usuario que se borra al salir.

Para gestionar la búsqueda de objetos interactiva se utiliza un script en el lado del cliente: `cliente.js`. El script contiene un objeto Ajax, el cual se envía en una petición GET con una cadena de texto al servidor cada vez que el usuario cambia un carácter. El servidor lo recibe, procesa el contenido y devuelve los productos encontrados al script del cliente. Cuando el cliente detecta la respuesta, parsea el contenido y genera un link.

### Front end.

El front end consta de los archivos html de inicio, de productos, de error, y de funcionalidades especiales de la página como Login, Logout y Checkout. Todos ellos usan la misma hoja de estilo css.

Se añaden los archivos de imagen, fuente, json y estilo necesarios. Todos los html comparten un mismo fichero de estilo.