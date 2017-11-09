# Instalación de Linkero

Puedes instalar o actualizar linkero con:

`$ pip install linkero --upgrade`

O lo puedes instalar desde el código fuente con:

```
$ git clone https://github.com/ingran/linkero.git --recursive
$ cd linkero
$ pip install .
```

<br>

## Crear script de arranque

### GNU/Linux

Estando en el directorio que contiene la carpeta del proyecto creado usando `linkero`, abrimos desde la consola de comandos un nuevo archivo con:

`nano start_linkero.sh`

Una vez abierto escribimos el siguiente código:

```
cd `dirname $0`
cd linkero_project_name
python project_main.py > /tmp/project.log 2>&1 &
```

O el siguiente código si no queremos guardar log:

```
cd `dirname $0`
cd linkero_project_name
python project_main.py > /dev/null &
```

Guardamos haciendo **CTRL+O** y salimos con **CTRL+X**.

Para poder ejecutar el script debemos habilitar los permisos de ejecución del fichero:

`chmod +x start_linkero.sh`

Con esto ya tendríamos la posibilidad de ejecutar el servicio de Linkero haciendo:

`./start_linkero.sh`

*Remarcar que es importante que dentro del script se invoque con python y no se ejecute directamente el `python_script.py`, ya que ocasionaría una modificación en el fichero que Git trackea al tener que otorgar al fichero privilegios de ejecución*

<br>

## Ejecutar el script al arrancar el servidor

### GNU/Linux

Incluir la siguiente línea en el fichero `etc/rc.local` que invoca al script `start_linkero.sh`:

`/path/start_linkero.sh &`

Donde `path` es la ruta en la que está el script de arranque, el cual debiera estar en la misma carpeta donde está la carpeta del proyecto creado usando `linkero`.
