![header](images/generals/header.png)

# PHPMyAdmin

## 
## Descripción

PHPMyAdmin es una herramienta escrita en PHP con la intención de manejar la administración de MySQL a través de páginas web, utilizando un navegador web. Actualmente puede crear y eliminar Bases de Datos, crear, eliminar y alterar tablas, borrar, editar y añadir campos, ejecutar cualquier sentencia SQL, administrar claves en campos, administrar privilegios, exportar datos en varios formatos y está disponible en 72 idiomas. Se encuentra disponible bajo la licencia GPL Versión 2.

## 
## Acerca de esta imagen

Para este propósito se utilizará la [imagen oficial](https://hub.docker.com/r/phpmyadmin/phpmyadmin) provista por phpmyadmin que tiene todo lo necesario para operar con una base de datos MySQL.

Comenzar descargando la imagen con el siguiente comando.

```sh
docker pull phpmyadmin/phpmyadmin
```

Si se necesitan entender y utilizar otras configuraciones distintas a la de esta demostración, en el [README de la imagen](https://hub.docker.com/r/phpmyadmin/phpmyadmin) se encuentran todos los detalles necesarios.

_Para esta demostración, el contenedor de phpmyadmin se comunicará con el motor de base de datos mysql creado previamente, utilizando la red mysql-net. Por esta razón, es necesario que el contenedor de la base de datos se encuentre corriendo._

## 
## Correr el contenedor


Crar una carpeta llamada docker_phpmyadmin_example con el siguiente comando.

```sh
mkdir docker_phpmyadmin_example && cd docker_phpmyadmin_example/
```

En el directorio raíz del proyecto, crear un script de bash que facilite la ejecución del contenedor.

```sh
touch run_phpadmin.sh && chmod +x run_phpadmin.sh
```

Agregar el siguiente contenido al script.

```bash
#!/bin/bash
CONTAINER_NAME=phpadmin
NETWORK_NAME=$1
MYSQL_HOST=$2
PORT=$3

echo "{$CONTAINER_NAME, net:$NETWORK_NAME, mysql:$MYSQL_HOST, p:$PORT}"

docker run \
--rm \
--detach \
--name $CONTAINER_NAME \
--network $NETWORK_NAME \
--env PMA_HOST=$MYSQL_HOST \
--publish $PORT:80 \
phpmyadmin/phpmyadmin
```

Explicación de los parámetros de ejecución:
 
* --rm: autodestruir el contenedor cuando finalice su ejecución.
* --detach: ejecutar el contenedor en segundo plano.
* --name $CONTAINER_NAME: el nombre del contenedor.
* --network mysql-net: La red a la que estará ligada el contenedor.
* --env PMA_HOST=$MYSQL_HOST: se le pasa como variable de entorno el nombre del contenedor de mysql.
* --publish $PORT:80: Bindear el puerto 80 del contenedor al puerto $HOST_PORT del localhost.
* phpmyadmin/phpmyadmin: la imagen a partir de la cual va a correr el contenedor.

Finalmente, correr el contenedor. A modo de ejemplo se ejecutará phpmyadmin en la red mysql-net, conectandose al servidor mysql-server y se expondrá el puerto 8085 donde se va a abrir phpmyadmin.

```sh
./run_phpadmin.sh mysql-net mysql-server 8085
```

Para probar el correcto funcionamiento, dirigirse a [http://localhost:8085](http://localhost:8085). Se debería ver la página de inicio de phpmyadmin. Ingresar con el usuario root y la contraseña userpass. Si todo funciona sin problemas, se debería tener acceso a la base de datos.

Para detener el contenedor, desde otra terminal ejecutar el siguiente comando.

```sh
docker stop phpadmin
```
  

![footer](images/generals/footer.png)