## Installation for development

>> NOTE : The only targeted/tested OS is currently GNU/Linux.
However it is very likely that it can work with little change on other UNIX-like (xBSD, MacOS?).
An explanation is also for an installation via Docker, which can make a deployment possible for other OS users (notably [Windows](https://docs.docker.com/docker-for-windows/), [FreeBSD](https://wiki.freebsd.org/Docker) or [MacOSX](https://docs.docker.com/docker-for-mac/))

### 1/ Installing the required packages on your system
* **Packages provided by `apt`:**
```
$ sudo apt-get install -y gcc libpython3.6-dev libopenblas-dev libopenblas-base python3.6 python3.6-dev nodejs python3-pip \
        libfreetype6-dev libfreetype6 libproj-dev libspatialindex-dev libv8-3.14-dev libffi-dev \
        nodejs nodejs-dev node-gyp npm redis-server libuv1-dev git wget libxslt1-dev libxml2 libxml2-dev
```

* **Manual installation of GDAL >= 2.1.0 :**
```
$ cd /tmp && wget http://download.osgeo.org/gdal/2.1.3/gdal-2.1.3.tar.gz && tar -xzf gdal-2.1.3.tar.gz && cd gdal-2.1.3
$ ./configure
$ make -s -j 4
$ sudo make install
```

* Other tools are/might be needed:
  - **`topojson`** (**required** by the application - installation via `npm -g install topojson`)
  - `babel-cli` (only for developpement - installation via `npm -g install babel-cli`)
  - `git` (only for developpement/contributing/etc. - installation via `apt-get install git`)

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

##### Launching the server application :
**With the `--dev` argument, js/css files are watched and the transpiled file is automatically built when changes occur.**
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

##### Launching the application:
**With the `--dev` argument, js/css files are watched and the transpiled file is automatically built when changes occur.**
```bash
(venv)$ magrit -p 9999 --dev
DEBUG:aioredis:Creating tcp connection to ('0.0.0.0', 6379)
INFO:magrit.main:serving on('0.0.0.0', 9999)
....
```

### 3/ Development
When started with `--dev` argument the application automatically transpile Javascript file when modified.  
If changes relate to the python application you have to restart it for them to be taken into account.