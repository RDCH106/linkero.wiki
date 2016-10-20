# Instalación de Linkero

Para la instalación de Linkero es necesario de estas 3 acciones:

- Instalar requisitos previos
- Descargar el proyecto con Git
- Crear un script de arranque


<br>
## Instalar requisitos previos

### **Linux**

#### *Python 2*
-------------------

Instalar Python 2:

`apt-get install python2`

Instalar el gestor de dependencias PIP:

`apt-get install python-pip`

Instalar dependencias:

* `pip install flask-restful`
* `pip install flask-sqlalchemy`
* `pip install flask-httpauth`
* `pip install passlib`
* `pip install itsdangerous`


#### *Python 3*
-------------------

Instalar Python 3:

`apt-get install python3`

Instalar el gestor de dependencias PIP:

`apt-get install python-pip`

Instalar dependencias:

* `pip install flask-restful`
* `pip install flask-sqlalchemy`
* `pip install flask-httpauth`
* `pip install passlib`
* `pip install itsdangerous`

<br>

**Nota:** Si tienes las 2 versiones instaladas, usa el numero de version adecuado al ejecutar los comandos de python y pip.

<br>
## Descargar

Para descargar el proyecto con git basta con ejecutar el siguiente comando:

`git clone https://github.com/RDCH106/linkero.git`


<br>
## Crear script de arranque

Estando en el directorio que contiene la carpeta `linkero`, abrimos desde la consola de comandos un nuevo archivo con:

`nano start_linkero.sh`

Una vez abierto escribimos el siguiente código:

```
cd `dirname $0`
cd linkero
python main.py > /tmp/linkero.log 2>&1 &
```

O el siguiente código si no queremos guardar log:

```
cd `dirname $0`
cd linkero
python main.py > /dev/null &
```

Guardamos haciendo **CTRL+O** y salimos con **CTRL+X**.

Para poder ejecutar el script debemos habilitar los permisos de ejecución del fichero:

`chmod +x start_linkero.sh`

Con esto ya tendríamos la posibilidad de ejecutar Baldur haciendo:

`./start_linkero.sh`

*Remarcar que es importante que dentro del script se invoque con python y no se ejecute directamente el `python_scripts.py`, ya que ocasionaría una modificación en el fichero que Git trackea al tener que otorgar al fichero privilegios de ejecución*

<br>
## Ejecutar el script al arrancar el servidor

Incluir la siguiente línea en el fichero `etc/rc.local` que invoca al script `start_linkero.sh`:

`/$(path_to_script)/start_linkero.sh &`

Donde `path` es la ruta en la que está el script de arranque, el cual debiera estar en la misma carpeta donde está la carpeta de `linkero`.
