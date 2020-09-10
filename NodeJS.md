![header](images/generals/header.png)

# NodeJS

## 
## Descripción

Node.js es un entorno en tiempo de ejecución multiplataforma, de código abierto, para la capa del servidor basado en el lenguaje de programación ECMAScript, asíncrono, con E/S de datos en una arquitectura orientada a eventos y basado en el motor V8 de Google.

Fue creado para la creación de programas de red altamente escalables, como por ejemplo, servidores web.​ Mantenido actualmente por la empresa Joyent. Al contrario que la mayoría del código JavaScript, no se ejecuta en un navegador, sino en el servidor. Además incluye un entorno REPL para depuración interactiva.

## 
## Acerca de esta imagen

Para este propósito se utilizará [una imagen a medida](https://hub.docker.com/r/abassi/nodejs-server) que tiene precargado NodeJS, junto con la herramienta nodemon que permite desplegar nuevamente la aplicación una vez que se realizan cambios en el código fuente, así como también varios paquetes de uso frecuente en el desarrollo de aplicaciones.

Comenzar descargando la imagen con el siguiente comando.

```sh
docker pull abassi/nodejs-server:10.0-dev
```

_El número 10 en el tag es por la versión de node y -dev porque es útil para desarrollo._


En caso que se quieran descargar extensiones, configuraciones, y demás, será necesario crear un Dockerfile, y luego compilar la imagen. Si se quiere un ejemplo de Dockerfile, en el [README de la imagen](https://hub.docker.com/r/abassi/nodejs-server) se encuentran todos los detalles necesarios. En principio es suficiente con dejar las configuraciones por defecto.

## 
## Proyecto de ejemplo

Para probar el funcionamiento de la imagen, crear una carpeta llamada nodejs_docker_example, dentro una carpeta llamada src, y dentro un archivo llamado index.js.

```sh
mkdir docker_nodejs_example
cd docker_nodejs_example/
mkdir src && cd src/
touch index.js
```

Agregar el siguiente contenido al archivo index.js.

```js
var express = require('express');
var app = express();

app.use(express.json());

app.get('/', function(req, res) {
   console.log("A new HTTP GET Request arrived");
   res.send("<h1>Hello from NodeJS within Docker container</h1>");
});

app.listen(8000, function(req, res) {
   console.log("Starting NodeJS APP from a container");
});
```

## 
## Correr el contenedor


En el directorio raíz del proyecto, crear un script de bash que facilite la ejecución del contenedor.

```sh
touch serve_node_app.sh && chmod +x serve_node_app.sh
```

Agregar el siguiente contenido al script.

```bash
#!/bin/bash
CONTAINER_NAME=nodejs-container
APP_DIR=$1
ENTRY_POINT=$2
HOST_PORT=$3
CONTAINER_SRC=/home/node/app/src

echo "{$CONTAINER_NAME, src:$APP_DIR, entry:$ENTRY_POINT, p:$HOST_PORT}"

docker run \
--rm \
--interactive \
--name $CONTAINER_NAME \
--publish $HOST_PORT:8000 \
--volume $APP_DIR:$CONTAINER_SRC \
abassi/nodejs-server:10.0-dev \
nodemon $CONTAINER_SRC/$ENTRY_POINT
```

Explicación de los parámetros de ejecución:
 
* --rm: autodestruir el contenedor cuando finalice su ejecución.
* --interactive: correr el contenedor de manera interactiva (que muestre su salida).
* --name $CONTAINER_NAME: el nombre del contenedor.
* --publish $HOST_PORT:8000: Bindear el puerto 8000 del contenedor al puerto $HOST_PORT del localhost.
* --volume $APP_DIR:/usr/src/app: Compartir el directorio con el código fuente en el host al directorio /usr/src/app del contenedor.
* abassi/nodejs-server:10.0-dev: la imagen a partir de la cual va a correr el contenedor.
* nodemon $CONTAINER_SRC/$ENTRY_POINT: Como el uso de la imagen es con fines de desarrollo, ejecutar la herramienta nodemon (en vez de node) para correr el archivo $ENTRY_POINT.

Finalmente, correr el contenedor. A modo de ejemplo se ejecutará el archivo index.js ubicado en el directorio “$PWD”/src en el puerto 8001.

```sh
./serve_node_app.sh "$PWD"/src index.js 8001
```

Para probar el correcto funcionamiento, dirigirse a [http://localhost:8001](http://localhost:8001). Se debería ver el mensaje de bienvenida del archivo index.js.


Para detener el contenedor presionar CTRL+C o bien desde otra terminal ejecutar el siguiente comando.


```sh
docker stop nodejs-container
```

![footer](images/generals/footer.png)