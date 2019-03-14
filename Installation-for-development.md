## Installation for development

>> NOTE : The only targeted/tested OS is currently GNU/Linux.
However it is very likely that it can work with little change on other UNIX-like (xBSD, MacOS?).
An explanation is also for an installation via Docker, which can make a deployment possible for other OS users (notably [Windows](https://docs.docker.com/docker-for-windows/), [FreeBSD](https://wiki.freebsd.org/Docker) or [MacOSX](https://docs.docker.com/docker-for-mac/))

### 1/ Installing the required packages on your system
* **Packages provided by `apt`:**
```
$ sudo apt-get install -y libpython3.6-dev python3.6 python3.6-dev python3-pip \
    libopenblas-dev libopenblas-base libfreetype6-dev libfreetype6 libproj-dev \
    libspatialindex-dev libv8-3.14-dev libffi-dev nodejs nodejs-dev node-gyp \
    libuv1-dev libxslt1-dev libxml2 libxml2-dev libkml-dev libgeos-dev \
    npm git gcc redis-server wget 
```

* **Manual installation of GDAL >= 2.2.0:**
```
$ wget http://download.osgeo.org/gdal/2.2.3/gdal-2.2.3.tar.gz
$ tar -xvf gdal-2.2.3.tar.gz
$ cd gdal-2.2.3/
$ ./configure --with-static-proj4=/usr/lib --with-geos
$ make -s -j 4
$ sudo make install
```

* **Other tools needed: `topojson`** (**required** by the application)
```
$ sudo npm -g install topojson
```

### 2/ Option A - Installing for development with no virtual-environment :
##### Installation / compilation of the extensions :
```bash
$ git clone https://github.com/riatelab/magrit
$ cd magrit
$ pip3.6 install -r requirements-dev.txt
$ python3.6 setup.py build_ext --inplace
```

##### Launching the redis service :
```bash
$ sudo service redis-server start
```

##### Installing the required libraries for the client application:
Go in the `client` folder and run `npm install` (no need to be root) to install JS dependencies and the various packages required to build the JS code (such as `webpack`):  
```
$ cd client/
$ npm install
$ cd ..
```

##### Launching the server application :
**With the `--dev` argument, js/css files are watched and a transpiled file is automatically built when changes occur.**
```bash
$ python3.6 magrit_app/app.py -p 9999 --dev
DEBUG:aioredis:Creating tcp connection to ('0.0.0.0', 6379)
INFO:magrit.main:serving on('0.0.0.0', 9999)
....
```

### 2/ Option B - Installing for development with a virtual-environment :
##### Installation / compilation of the extensions :
```bash
$ sudo service redis-server start
$ git clone https://github.com/riatelab/magrit
$ cd magrit
$ virtualenv venv -p /usr/bin/python3.6
$ source venv/bin/activate
(venv)$ pip install -r requirements-dev.txt
(venv)$ python setup.py install
```


##### Installing the required libraries for the client application:
Go in the `client` folder and run `npm install` (no need to be root) to install JS dependencies and the various packages required to build the JS code (such as `webpack`):  
```
$ cd client/
$ npm install
$ cd ..
```


##### Launching the application:
**With the `--dev` argument, js/css files are watched and a transpiled file is automatically built when changes occur.**
```bash
(venv)$ magrit -p 9999 --dev
DEBUG:aioredis:Creating tcp connection to ('0.0.0.0', 6379)
INFO:magrit.main:serving on('0.0.0.0', 9999)
....
```

### 3/ Development
When started with `--dev` argument the application automatically transpile JavaScript files when modified.  
If changes relate to the python application you have to restart it for them to be taken into account.