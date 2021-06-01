* [Archivos Práctica 4](https://github.com/mrojbar/2020-2021-LTAW-Practicas/tree/main/P4)

# Indice
* [Manual de usuario](#MU)
* [Documentación técnica](#DT)

<a name="MU"></a>
## Manual de usuario.
1. Descargar los archivos de la carpeta P4.
2. Ir a la carpeta descargada y ejecutar el comando `npm install` en la consola, o instalar manualmente los módulos `colors` `express` `socket.io` `websockets` `electron` `ip` y `qrcode` con `npm i "modulo"`.
3. Ejecutar el comando `npm start`
4. Dirigirse a la url: `localhost:9000` en un navegador.
5. Pinchar en el enlace de Chat.
6. Abrir tantas páginas de chat en el navegador como queramos repitiendo los pasos 4 y 5.

Las funcionalidades del chat son las mismas que en la práctica 3, sumando algunas diferencias:

Al iniciar el server ahora este se abre en una aplicación de escritorio con una interfaz. Esta aplicación permite leer la siguiente información en la barra lateral izquierda:
* Número de usuarios conectados en el momento actual.
* Versiones de Node, Electror, y Chrome.
* Dirección IP local a la que se deben conectar los clientes, y código QR generado con dicha dirección como mejora opcional.
* Arquitectura y plataforma del equipo del server.

En la parte derecha el usuario del server además puede ver todos los mensajes que se están intercambiando en el chat, incluidos los suyos, y mandar un mensaje global de prueba a todos los usuarios, además de un mensaje global personalizado mediante el recuadro de entrada de texto como mejora opcional.

Los usuarios de los clientes tienen las mismas funcionalidades que en la práctica 3.

<a name="DT"></a>
## Documentación técnica.

### Back end.

El servidor `chat_server.js` ahora importa el módulo electron para añadir una comunicación entre el proceso de principal y el proceso de renderizado que permiten generar la interfaz del servidor.

Cuando electron está listo se crea una variable para la ventana principal del render con las dimensiones adecuadas. Se permite que la ventana tenga acceso al sistema para que podamos mostrar esa información por la interfaz y se carga la interfaz en la ventana, en este caso es un fichero html de chat específico para el servidor. Se generan los datos de información a mostrar en un array el cual se envía al render de electron.
Cada vez que se genera un cambio en la interfaz como el número de usuarios o las conexiones y desconexiones, se manda una orden al render de electron.

En el fichero de script `chat_server_script.js` recibimos los datos de información, los cuales se procesan para ser representados por el render en el archivo html de la interfaz. Además, si se envía un mensaje de test o un mensaje global desde el html, el script lo manda desde el render al main para que el proceso main lo pueda mandar por el socket.

### Front end.

El front end consta de los archivos html y estilo del cliente. La página html de chat contiene la pantalla de mensajes y el cuadro para enviar mensajes.

Además se añaden los ficheros de html y estilo del servidor, los cuales son manejados por el renderer de electron para generar en el momento los datos que aparecen por la interfaz de la aplicación.