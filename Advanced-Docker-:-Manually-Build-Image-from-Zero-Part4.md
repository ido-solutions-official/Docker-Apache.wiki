## Continue from Part3

# Part 4 : install `Flask` and `mod_wsgi`

**step4.1** : install `Flask`

On `Dockerfile` add theses lines before ENTRYPOINT;

```
.
..
...
EXPOSE 80

# install Flask
RUN pip3 install Flask

# copy files from Local machine into Containe
COPY ./index.html /usr/local/apache2/htdocs/

#Start server when run Container
ENTRYPOINT ["httpd", "-D", "FOREGROUND", "-e", "info"]
```

**step4.2** : install `mod_wsgi`

On `Dockerfile` add theses lines before ENTRYPOINT;

```
.
..
...
# install Flask, and  other Python packages
RUN pip3 install Flask

# install mod_wsgi
ENV MOD_WSGI_VERSION 4.6.5
RUN set -ex; \
	mkdir -p /tmp &&\
	wget -O /tmp/mod_wsgi.tar.gz https://github.com/GrahamDumpleton/mod_wsgi/archive/$MOD_WSGI_VERSION.tar.gz &&\
        tar -zxvf /tmp/mod_wsgi.tar.gz &&\
        rm /tmp/mod_wsgi.tar.gz &&\
        cd mod_wsgi-$MOD_WSGI_VERSION &&\
        ./configure \
            --with-apx=/usr/local/apache2/bin/apxs \
            --with-python=/usr/local/bin/python3.6 \
        &&\
        make &&\
        make install clean &&\
        cd .. &&\
        rm -rf /tmp &&\
        rm -rf mod_wsgi-$MOD_WSGI_VERSION

# copy files from Local machine into Container
COPY ./index.html /usr/local/apache2/htdocs/

#Start server when run Container
ENTRYPOINT ["httpd", "-D", "FOREGROUND", "-e", "info"]

```
**step4.3** : create simple `Flask` App

In `project` directory create folder `app` with `app.py` and `wsgi.py`
```
project
|_Dockerfile
|_index.html
|_app
  |_app.py
  |_wsgi.py
```
in `app.py` add these lines;
```
from flask import Flask
app = Flask(__name__)

@app.route('/')
def hello_world():
    return 'Flask is running : Hello, World!'
```
in `wsgi.py` add these lines;
```
import sys
path = '/usr/local/python/app'
if path not in sys.path:
	sys.path.insert(0, path)

from app import app as application
```

**step4.4** : create simple Apache-mod_wsgi config

In `project` directory create a file, `wsgi.conf`
```
project
|_Dockerfile
|_index.html
|_wsgi.conf
|_app
  |_app.py
  |_wsgi.py

```
in `wsgi.conf` add these lines;
```
# Apache httpd v2.4 minimal configuration
ServerRoot "/usr/local/apache2"

# Minimum modules needed
LoadModule mpm_event_module modules/mod_mpm_event.so
LoadModule log_config_module modules/mod_log_config.so
LoadModule mime_module modules/mod_mime.so
LoadModule dir_module modules/mod_dir.so
LoadModule authz_core_module modules/mod_authz_core.so
LoadModule unixd_module modules/mod_unixd.so

# Mime location
TypesConfig conf/mime.types

# Pid location
PidFile logs/httpd.pid

# Comment this out if running httpd as a non root user
# User nobody

# Port to Listen on
Listen 80

# Errors go to their own log
ErrorLog logs/error_log

# Access log
LogFormat "%h %l %u %t \"%r\" %>s %b" common
CustomLog logs/access_log common

# Denied root access
<Directory />
  AllowOverride None
  Require all denied
</Directory>

# serve files from its Document root
DocumentRoot "/usr/local/apache2/htdocs"

# Directory index
DirectoryIndex index.html

# Allow documents to be served from the DocumentRoot
#<Directory "/usr/local/apache2/htdocs">
#  Require all granted
#</Directory>

# served with wsgi_config
LoadModule wsgi_module modules/mod_wsgi.so
WSGIScriptAlias / /usr/local/python/app/wsgi.py

<Directory /usr/local/python/app>
    Require all granted
</Directory>
```
with `wsgi.conf`, Apache will load `mod_wsgi.so` and look up for `wsgi.py` in `/usr/local/python/app/wsgi.py` instead of searching for static files in `/usr/local/apache2/htdocs`

# See the fruit of our work
just `cd` into `project` folder then build this Image and run it;

on Terminal, inside `project` folder, where `Dockerfile` is
```
docker build -t fin1 .
docker run -dit --name con1 -p 127.0.0.1 fin1
```
go visit [http://localhost:8080](http://localhost:8080) or [http://127.0.0.1:8080](http://127.0.0.1:8080) to see our `Flask` app running. [Read more on how to play with Flask here](https://github.com/ido-solutions-official/flask-website)


***


# Epilogue : Hooray ! We got our first home-brew Image
To go even further beyond on Web App, we could use the same procedure to add more packages such as Database, Crawler, or Security. That is up to you, folks 😁 😁 

Before we finished, [All files in the tutorial is located here.](https://github.com/ido-solutions-official/Docker-Apache)

Thank you. We are happy that you reach the end of this journey with us

Best Regards

iDO