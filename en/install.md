# Installing Linkero

You have to follow 3 steps:

- Install dependencies.
- Clone project from git
- Create a script to launch the service

<br>

## Dependencies

### **Linux**

#### *Python 2*
-------------------

Install python 2:

`apt-get install python2`

Install PIP, python package manager:

`apt-get install python-pip`

Install these dependencies:

* `pip install flask-restful`
* `pip install flask-sqlalchemy`
* `pip install flask-httpauth`
* `pip install passlib`
* `pip install itsdangerous`


#### *Python 3*
-------------------

Install python 3:

`apt-get install python3`

Install PIP, python package manager:

`apt-get install python-pip`

Install these dependencies:

* `pip install flask-restful`
* `pip install flask-sqlalchemy`
* `pip install flask-httpauth`
* `pip install passlib`
* `pip install itsdangerous`

<br>

**Note:** If you have both versions installed, just add number version when execute python and pip.

<br>
## Download the repository

To download the project execute:

`git clone https://github.com/RDCH106/linkero.git`

<br>
## Create launcher script

Go to the directory containing `linkero` folder, open the sheel and execute nano:

`nano start_linkero.sh`

Inside, write this piece of code if you want to save log:

```
cd `dirname $0`
cd linkero
python main.py > /tmp/linkero.log 2>&1 &
```

Or this one if you don´t want logs:

```
cd `dirname $0`
cd linkero
python main.py > /dev/null &
```

Then, save the file with **CTRL+O** y close the editor **CTRL+X**.

Set up execution permission on the script:

`chmod +x start_linkero.sh`

Execute the script:

`./start_linkero.sh`

*It is important to highlight that you must use the script and not to execute  `python_scripts.py`. If you do that, the file will need execution permissions and it will modify file into git*

<br>
## Executing the script automatically when launching the server

If you add into `etc/rc.local` file a line to execute the script `start_linkero.sh`:

`/$(path_to_script)/start_linkero.sh &`

Where `path_to_script` is the path containing the script, with `linkero` folder.
