![header](images/generals/header.png)

# MySQL

## 
## Descripción

MySQL es un sistema de gestión de bases de datos relacionales de código abierto (RDBMS, por sus siglas en inglés) con un modelo cliente-servidor. RDBMS es un software o servicio utilizado para crear y administrar bases de datos basadas en un modelo relacional.

## 
## Acerca de esta imagen

Para este propósito se utilizará la [imagen oficial](https://hub.docker.com/_/mysql) del motor de base de datos MySQL en su versión 5.7 que es la última versión de MySQL que permite conexiones con la base de datos sin encriptar (muy útil para conectarse con usuario y contraseña en texto plano).

Para descargar la imagen, ejecutar el siguiente comando.

```sh
docker pull mysql:5.7
```

Si se necesitan entender y utilizar otras configuraciones distintas a la de esta demostración, [en el README de la imagen](https://hub.docker.com/_/mysql) se encuentran todos los detalles necesarios.

Como la base de datos debe estar conectada a otros procesos (administradores, codigo PHP o JS, etc.), primero es necesario crear una red para poder permitir esas conexiones.

_Las redes en Docker son mecanismos para comunicar los contenedores. Hay distintas configuraciones de red, que están detalladas en la documentación oficial de Docker._

Crear una red llamada “mysql-net” con el siguiente comando:

```
docker network create --driver bridge mysql-net
```

## 
## Correr el contenedor


Crear una carpeta llamada docker_mysql_example y un directorio llamado database, donde se alojará la base de datos físicamente.

```sh
mkdir docker_mysql_example && cd docker_mysql_example/
mkdir database
```

En el directorio raíz del proyecto, crear un script de bash que facilite la ejecución del contenedor.

```sh
touch start_mysql.sh && chmod +x start_mysql.sh
```

Agregar el siguiente contenido al script.

```bash
#!/bin/bash
CONTAINER_NAME=mysql-server
NETWORK_NAME=$1
DATABASE_DIR=$2

echo "{container:$CONTAINER_NAME, net:$NETWORK_NAME, db:$DATABASE_DIR}"

docker run \
--rm \
--detach \
--name $CONTAINER_NAME \
--network $NETWORK_NAME \
--env MYSQL_ROOT_PASSWORD=userpass \
--volume $DATABASE_DIR:/var/lib/mysql \
mysql:5.7
```

Explicación de los parámetros de ejecución:

 
* --rm: autodestruir el contenedor cuando finalice su ejecución.
* --detach: ejecutar el contenedor en segundo plano.
* --name $CONTAINER_NAME: el nombre del contenedor.
* --network $NETWORK_NAME: La red a la que estará ligada el contenedor.
* --env MYSQL_ROOT_PASSWORD=userpass: El flag --env indica que al iniciar el contenedor se creará una variable de entorno llamada MYSQL_ROOT_PASSWORD con el contenido * “userpass” (puede cambiarse).
* --volume $DATABASE_DIR:/var/lib/mysql: Compartir un directorio donde se alojará la base de datos entre el contenedor y el host.
* mysql:5.7: la imagen a partir de la cual va a correr el contenedor.


Finalmente, correr el contenedor. A modo de ejemplo se correrá el motor de base de datos MySQL en la red de Docker “mysql-net” y sirviendo la base de datos alojada en el directorio "$PWD"/database.

```sh
./start_mysql.sh mysql-net "$PWD"/database
```

Para probar el correcto funcionamiento, unirse al contenedor desde una terminal con el comando a continuación ejecutando bash dentro del mismo. Debería mostrarse un prompt (# o >) que indica que se está dentro del contenedor (salir con CTRL+D).

```
docker exec -it mysql-server bash
```

Para detener el contenedor, desde otra terminal ejecutar el siguiente comando.

```
docker stop mysql-server
```
  
  
![footer](images/generals/footer.png)