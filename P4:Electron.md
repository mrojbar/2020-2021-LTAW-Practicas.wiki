* [Archivos Práctica 1](https://github.com/mrojbar/2020-2021-LTAW-Practicas/tree/main/P1)

# Indice
* [Manual de usuario](#MU)
* [Documentación técnica](#DT)

<a name="MU"></a>
## Manual de usuario.
1. Descargar los archivos de la carpeta P4.
2. Ir a la carpeta descargada y ejecutar el comando `npm install` en la consola, o instalar manualmente los módulos `colors` `express` `socket.io` `websockets` `electron` `ip` y `qrcode` con `npm i "modulo"`.
3. Ejecutar el comando `node chat_server.js`
4. Dirigirse a la url: `localhost:9000` en un navegador.
5. Pinchar en el enlace de Chat.
6. Abrir tantas páginas de chat en el navegador como queramos repitiendo los pasos 4 y 5.

El usuario puede escribir los mensajes en la barra inferior de mensajes del chat y pulsar enter. El mensaje llegará a todos los usuarios.

Si un nuevo usuario se une a la conversación todos los usuarios reciben un mensaje del server, y lo mismo si un usuario abandona el chat.

El usuario puede usar los siguientes comandos para recibir únicamente él los mensajes generados por el server: 
* `/help` para recibir la lista de comandos.
* `/list` para listar el número de usuarios activos.
* `/hello` para recibir un saludo del server.
* `/date` para recibir la hora y fecha actuales.
* `/` seguido de cualquier comando inválido genera un mensaje de error.

<a name="DT"></a>
## Documentación técnica.

### Back end.

El back end consta de un servidor `chat_server.js` asíncrono que atiende las peticiones de los clientes. Las peticiones http se atienden con express, y solo se atiende la petición http del recurso raíz, la cual genera un enlace a la página html del chat con sus ficheros asociados de estilo y script dentro de la carpeta public.

Una vez dentro del chat, el server usa únicamente socket.io para atender las peticiones de websockets de ese cliente. Cuando se detecta una nueva conexión, se genera un evento de nueva conexión, y lo mismo para cada desconexión.
En caso de detectarse un evento de mensaje se busca si el primer caracter en una barra `/`, se devuelve una respuesta de comando solo en el socket del cliente y si no, se envía al resto de usuarios en forma de broadcast.

Del lado del cliente, el script `chat_client.js` abre un socket para comunicarse con el server. Cada mensaje nuevo detectado en el cuadro de mensajes del `chat.html` se envía mediante un socket al server.

### Front end.

El front end consta de los archivos html y estilo del cliente. La página html de chat contiene la pantalla de mensajes y el cuadro para enviar mensajes.