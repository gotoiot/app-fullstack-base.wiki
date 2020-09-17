![header](images/generals/header.png)

Author: Agustin Bassi - Brian Ducca - Santiago Germino 2020

# Desarrollo de Aplicaciones Web Wiki

## Tabla de contenidos


* [Introducción](#introducción)
* [Instalación de dependencias](#instalación-de-dependencias)
	* [Docker y Docker Compose](#docker-y-docker-compose)
* [Correr la aplicación web](#correr-la-aplicación-web)
	* [Fork del repositorio en GitHub](#fork-del-repositorio-en-github)
	* [Descargar el fork](#probar-la-aplicacion)
	* [Levantar servicios](#levantar-servicios)
	* [Prueba de los servicios](#prueba-de-los-servicios)
	* [Compilador de Typescript](#compilador-de-typescript)
* [Organización del proyecto](#organizacioón-del-proyecto)
* [Base de datos](#base-de-datos)
* [Licencia](#licencia)

## Introducción

Este repositorio de GitHub sirve como base para todas las clases del curso **Desarrollo de Aplicaciones Web** de la Carrera de Especialización en IoT de la FIUBA. 

El trabajo de la cursada se realizará sobre una copia de este repositorio en la cuenta personal de GitHub del alumno. En cada clase, el alumno actualizará su propio repositorio con las prácticas realizadas.

Se comenzará la cursada con un entorno que dispone de las herramientas necesarias y la estructura vacia de una aplicación web. Se irá trabajando clase a clase, de forma incremental, en diferentes aspectos de dicha aplicación. Al finalizar la cursada, el alumno contará con una aplicación web completamente desarrollada y funcional.

En la siguiente figura se observa un diagrama general de la arquitecuta de la aplicación y las herramientas utilizadas durante el dictado del curso:

![architecture](images/generals/arch.png)

Las herramientas no se instalarán una a una de manera individual, sino que se ofrecen listas para usar. A tal fin se encuentran encapsuladas en contenedores [Docker](https://es.wikipedia.org/wiki/Docker_(software)). La interoperabilidad entre contenedores se logra mediante el uso de la herramienta [Docker Compose](https://docs.docker.com/compose/).

Para obtener más información sobre cada una de las imágenes, en los READMEs de esta wiki que se listan a continuación está la información detallada.

* [Typescript](https://github.com/ce-iot/daw-project-template/wiki/Typescript)
* [MySQL](https://github.com/ce-iot/daw-project-template/wiki/MySQL)
* [PHPMyAdmin](https://github.com/ce-iot/daw-project-template/wiki/PhpMyAdmin)
* [NodeJS](https://github.com/ce-iot/daw-project-template/wiki/NodeJS)

El [navegador o cliente web](https://es.wikipedia.org/wiki/Navegador_web) se comunica con el servicio web ejecutado en un servidor [Node.js](https://es.wikipedia.org/wiki/Node.js) mediante el envío de requests [HTTP](https://es.wikipedia.org/wiki/Protocolo_de_transferencia_de_hipertexto). Una vez establecida la conexión y realizado el intercambio de datos, el navegador presenta la aplicación web (en este ejemplo, un panel de control de domótica para el hogar) como se observa en la siguiente figura:

![client-running](images/generals/client-running.png)

A continuación se listan los pasos para obtener el material requerido por la cursada.

## Instalación de dependencias

### Docker y Docker Compose

Se deberán instalar las herramientas **Docker** y **Docker Compose**. Las mismas son gratuitas y estan disponibles para su instalación en varios sistemas operativos. Las instrucciones para instalar en Ubuntu o Debian, en una terminal de root, son las siguientes (recordar reemplazar USUARIO por el nombre de usuario común que utilizará docker):

```
apt install docker docker-compose
usermod -aG docker USUARIO
```

Luego de ejecutar estos comandos será necesario reiniciar el sistema.

## Correr la aplicación web

### Fork del repositorio en GitHub

Se deberá realizar una [bifurcación o fork](https://es.wikipedia.org/wiki/Bifurcaci%C3%B3n_(desarrollo_de_software)), en la cuenta personal de GitHub de cada alumno, del repositorio del curso. Para esto tomar como base los siguientes pasos:

1. Entrar a GitHub con la cuenta personal del alumno.
2. Ir al repositorio oficial del curso en [https://github.com/ce-iot/daw-project-template](https://github.com/ce-iot/daw-project-template).
3. En la esquina superior derecha de la pantalla se muestra un botón llamado "Fork". Presionarlo para iniciar el proceso de copia.
4. GitHub consultará "En donde realizar el fork", responder con un click en la cuenta personal del alumno.
5. El repositorio quedará alojado en la cuenta GitHub del alumno con el nombre `daw-project-template`. Es necesario renombrar el repositorio a `daw-project`. Para esto ingresar al repositorio en Github, ir a `Settings` (esquina superior derecha) y cambiar el campo `Repository name` adecuadamente.

## Descargar el fork

Para descargar el repositorio desde la cuenta personal del alumno, ejecutar los siguientes comandos en una terminal de linux. Notar que se debe reemplazar la palabra "USUARIO" por el nombre de la cuenta del alumno en GitHub.

```
git clone https://github.com/USUARIO/daw-project-template.git
cd daw-project-template/
```

## Levantar servicios

Los servicios de las herramientas utilizadas deben iniciarse mediante un comando ejecutado en una terminal de linux y dentro de la carpeta "daw-project". Continuando desde las instrucciones anteriores, el comando es el siguiente:

```
docker-compose up
```

Los servicios que se desplegarán son los siguientes:

* compilador de Typescript
* motor Node.js 10
* base de datos MySQL 5.7
* administrador de base de datos PHPMyAdmin.

Para detener estos servicios, presionar `CTRL+C` en la terminal desde donde se iniciaron.

## Prueba de los servicios

Para probar el correcto funcionamiento de los servicios básicos sobre los que correrá la futura aplicación web, visitar las siguientes direcciones locales desde un navegador web:

* [http://localhost:8000/](http://localhost:8000/) visualiza la aplicación servida por Node.js. 
* [http://localhost:8001/](http://localhost:8001/) se accede al administrador de bases de datos PHPMyAdmin.

_Para acceder a la base de datos MySQL desde PHPMyAdmin se deberá ingresar el usuario y contraseña de la misma tal como figuran en el archivo `docker-compose.yml`_

## Compilador de Typescript

El servicio de compilación de Typescript a Javascript, creado en el archivo `docker-compose.yml` bajo el nombre `ts-compiler`, se utiliza en la fase de desarrollo del proyecto para ir compilando de manera automática el código desarrollado en Typescript a Javascript, para ser interpretado por el navegador web. Cuando el codigo esta listo se puede quitar este servicio del archivo `docker-compose.yml`.

El codigo a compilar se toma de la carpeta `src/front/ts` y el codigo compilado se guarda en `src/front/js` de manera automática a medida que el código Typescript (archivos .ts) sufra modificaciones. 

Si bien el servicio de compilación inicia automáticamente cuando se ejecuta el comando `docker-compose up`, para compilar el código Typescript de manera aislada (es decir, sin ejecutar el resto de los servicios), ejecutar el siguiente comando.

```
docker-compose up ts-compiler
```

A medida que se realicen modificaciones en el código Typescript, el compilador notará esos cambios y realizará la compilación a Javascript. 

Para detener el compilador presionar `CTRL+C`, o bien desde otra terminal ejecutar el siguiente comando.

```
docker-compose down
```

## Organización del proyecto

Se decidió utilizar la siguiente estructura de directorios y archivos para alojar los servicios en Docker y el código fuente de la aplicación web. En la siguiente ilustración se observa dicha estructura y la descripción de cada elemento contenido en la misma.

```sh
├── db                          # directorio de la DB
│   ├── data                    # estructura y datos de la DB
│   └── dumps                   # directorio de estructuras de la DB
│       └── smart_home.sql      # estructura con la base de datos "smart_home"
├── doc                         # documentacion general del proyecto
└── src                         # directorio codigo fuente
│   ├── back                    # directorio para el backend de la aplicacion
│   │   ├── index.js            # codigo principal del backend
│   │   ├── mysql-connector.js  # codigo de conexion a la base de datos
│   │   ├── package.json        # configuracion de proyecto NodeJS
│   │   └── package-lock.json   # configuracion de proyecto NodeJS
│   └── front                   # directorio para el frontend de la aplicacion
│       ├── index.html          # archivo principal del cliente HTML
│       ├── js                  # codigo javascript (compilado con compilador TS)
│       ├── static              # archivos que no cambian (imagenes, CSS, fuentes)
│       └── ts                  # codigo typescript (a compilar)
├── docker-compose.yml          # archivo donde se aloja la configuracion completa
├── README.md                   # este archivo
├── CHANGELOG.md                # archivo para guardar los cambios del proyecto
├── LICENSE.md                  # licencia
```

En el archivo `CHANGELOG.md` se deberá completar el historial de cambios del proyecto.

## Base de datos

La base de datos es MYSQL 5.7. El proposito de utiizar esta base es que no se requieren certificados para acceder a la base de datos, solo usuario y password. Para realizar un cambio de usuario o password se debe realizar una adecuada configuracion en el archivo `docker-compose.yml`.

Al iniciar el servicio `mysql-server`, desde el archivo `db/dumps/smart_home.sql` se toma la estructura de la base datos, y si esta no existe, la crea automaticamente.

Se utiliza este mecanismo a fin de iniciar la base de datos por única vez, ya que los comandos SQL allí contenidos no afectan el contenido de una base de datos ya iniciada.

## Licencia

Este proyecto es publicado bajo licencia GPLV3+.
  

![footer](images/generals/footer.png)