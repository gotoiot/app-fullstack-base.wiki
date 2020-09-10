![header](images/generals/header.png)

# Typescript

## 
## Descripción


TypeScript es un lenguaje de programación libre y de código abierto, desarrollado y mantenido por Microsoft desde mediados de 2012. Es un superconjunto de JavaScript, que esencialmente añade tipado estático y objetos basados en clases. TypeScript puede ser usado en el lado del cliente o del servidor. El proceso se trata de escribir código en Typescript, y a través de su compilador,  traducirlo a código Javascript.

## 
## Acerca de esta imagen


Para este propósito se utilizará una imagen de [harmish](https://hub.docker.com/r/harmish/typescript), que tiene precargado el compilador de TypeScript, con todo el ecosistema necesario para funcionar.


Para descargar la imagen con el siguiente comando.

```sh
docker pull harmish/typescript
```

En caso que se quieran agregar extensiones, configuraciones, y demás, será necesario crear un Dockerfile, y luego compilar la imagen. En principio es suficiente con dejar las configuraciones por defecto.

## 
## Proyecto de ejemplo


Para probar el funcionamiento de la imagen, crear una carpeta llamada docker_typescript_example, y dentro de esta crear una carpeta js/ y otra ts/, que contendrá un archivo de ejemplo llamado hello.ts para compilar.

```sh
mkdir docker_typescript_example
cd docker_typescript_example/
mkdir src
mkdir js
cd src/
touch hello.ts
```

Agregar el siguiente contenido al archivo hello.ts:

```javascript
function greeter(person) {
   return "Hello, " + person;
}

let user = "TypesScript User";

document.body.innerHTML = greeter(user);
```

Para utilizar el compilador de typescript es necesario que, en el directorio donde está el código fuente de typescript, exista un archivo llamado tsconfig.json con las configuraciones de compilación.


Crear el archivo tsconfig.json.

```
touch tsconfig.json
```

Agregar el siguiente contenido al archivo tsconfig.json.

```js
{
   "compilerOptions": {
       "target": "es5",
       "module": "commonjs",
       "sourceMap": false,
       "outDir": "../js/"
   }
}
```

## 
## Correr el contenedor


En el directorio raíz del proyecto, crear un script de bash que facilite la ejecución del contenedor.

```sh
touch compile_ts.sh
chmod +x compile_ts.sh
```

Agregar el siguiente contenido al script.

```bash
#!/bin/bash
CONTAINER_NAME=ts_compiler
INPUT_DIR=$1
OUTPUT_DIR=$2

echo "{$CONTAINER_NAME, input:$INPUT_DIR, outup:$OUTPUT_DIR}"

docker run \
--rm \
--interactive \
--name $CONTAINER_NAME \
--user "$(id -u):$(id -g)" \
--volume $INPUT_DIR:/workspace \
--volume $OUTPUT_DIR:/output \
harmish/typescript \
tsc \
--project /workspace \
--outDir /output \
--watch \
--pretty true
```


Explicación de los parámetros de ejecución:

 
* --rm: autodestruir el contenedor cuando finalice su ejecución.
* --interactive: correr el contenedor de manera interactiva (que muestre su salida).
* --name $CONTAINER_NAME: el nombre del contenedor.
* --user "$(id -u):$(id -g)": para correr el comando con los mismos permisos que el usuario actual. Si no se pusiera esta opción, docker por defecto corre como root, por * ende, los nuevos directorios creados no tendría permisos de usuario.
* --volume $INPUT_DIR:/workspace: donde está el código fuente y el archivo tsconfig.json.
* --volume $OUTPUT_DIR:/workspace: donde se enviarán los archivos compilados.
* harmish/typescript: es el nombre de la imagen
* tsc: es el comando para ejecutar el compilador de typescript.
* --project /workspace: que tome como directorio de archivo(s) fuentes al volumen “app” (creado en la opción --volume)
* --outDir /output: el directorio donde se enviarán los archivos compilados a javascript.
* --pretty true: para mostrar en colores los errores y warnings.
* --watch: para monitorear constantemente el directorio con los archivos typescript



Finalmente, correr el contenedor. A modo de ejemplo se ejecutará el compilador en el directorio “$PWD”/src/ y los archivos compilados se guardarán en “$PWD/js/” (esto generará el archivo hello.js en js/).

```sh
./compile_ts.sh "$PWD"/src/ "$PWD"/js/
```

Para detener el contenedor, desde otra terminal ejecutar el siguiente comando.

```
docker stop ts_compiler
```

![footer](images/generals/footer.png)