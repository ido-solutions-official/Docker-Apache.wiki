# Docker Image 101 : Quick start with Apache webserver
[Credit : Offical Apache Docker page](https://hub.docker.com/_/httpd)

We are going to install Apache Webserver using Docker. [If you are interested, see more instructions on how to install Apache here.](https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-ubuntu-18-04)

# What is Apache Webserver ?
![Apache HTTP](https://raw.githubusercontent.com/docker-library/docs/8e367edd887f5fe876890a0ab4d08806527a1571/httpd/logo.png)

Form Wikipedia;
> The Apache HTTP Server, colloquially called Apache, is a Web server application notable for playing a key role in the initial growth of the World Wide Web. Originally based on the NCSA HTTPd server, development of Apache began in early 1995 after work on the NCSA code stalled. Apache quickly overtook NCSA HTTPd as the dominant HTTP server, and has remained the most popular HTTP server in use since April 1996.

# Quick Start with Docker
**STEP#1** : Create your project folder
for example, `cd` to your Desktop and create **docker** folder

on Terminal
```
cd ~/Desktop
mkdir docker
```

**STEP#2** : Create _Dockerfile_

on Terminal
```
touch Dockerfile

```
**STEP#3** : Edit _Dockerfile_ using your text editor with the following lines, then save.

on Text Editor
```
FROM httpd:2.4
COPY ./index.html /usr/local/apache2/htdocs/
```
**STEP#4** : Create simple `.html` under **docker** folder i.e. `index.html`

on Text Editor
```
<!DOCTYPE html>
<html>
<head>
	<title>Apache HTTP served</title>
</head>
<body>
This is website running on Apache Webserver !!!
</body>
</html>
```

our Directory should look like this
```
docker
|_ Dockerfile
|_ index.html
```

**STEP#5** : Build and run Docker Image.

on Terminal, in `docker` folder
```
sudo docker build -t my-apache2 .
sudo docker run -dit --name my-running-app -p 8080:80 my-apache2
```

**STEP#6** : visit [http://localhost:8080/](http://localhost:8080/) and see Apache Webserver running

# Extra

Useful Docker commands

**Extra#1 : List all Running Container**

on Terminal
```
sudo docker ps
```
From Apache's example, We would get response similar to these

```
CONTAINER ID        IMAGE               COMMAND              CREATED             STATUS              PORTS                  NAMES
1cdd87b39ea2        my-apache2          "httpd-foreground"   6 minutes ago       Up 6 minutes        0.0.0.0:8080->80/tcp   my-running-app

```

**Extra#2 : Stop Running Container**

on Terminal, using `[CONTAINERID or NAMES]` as input
```
sudo docker stop my-running-app

or

sudo docker stop 1cdd87b39ea2

```
***
**On Linux(i.e. Ubuntu)** ,please verify that **Apparmour** is protecting our container or not by running

on Terminal
```
sudo aa-status
```
response
```
...
...
13 processes are in enforce mode.
   /sbin/dhclient (1831) 
   /usr/sbin/cups-browsed (1105) 
   /usr/sbin/cupsd (949) 
   docker-default (3685) 
   docker-default (21256) 
   docker-default (21316) 
   docker-default (21317) 
   docker-default (21318) 
   snap.docker.dockerd (1363) 
   snap.docker.dockerd (2391) 
   snap.docker.dockerd (3380) 
   snap.docker.dockerd (3399) 
   snap.docker.dockerd (3415) 
0 processes are in complain mode.
...
...
```
if it does protect our container like in a response, We must temporary turn it off before stop/kill our container by

on Terminal
```
sudo systemctl disable apparmor.service --now
sudo service apparmor teardown
```
Then We should be able to stop/kill container now.
***

**Extra#3 : Restart the Stopped Container**

on Terminal, list all container by
```
sudo docker ps -a
```

To restart, using `[CONTAINERID or NAMES]` as input, simply type:
```
sudo docker restart my-running-app
```

**Extra#4 : Remove whole Container**

on Terminal, list all container by
```
sudo docker ps -a
```

To remove, using `[CONTAINERID or NAMES]` as input, simply type:

```
sudo docker rm my-running-app
```

**Extra#5 : List all Image on a computer**

on Terminal, list all Images currently present as
```
sudo docker images
```

**Extra#6 : Too lazy to build Image, just use `docker pull` to get Image**

on Terminal, list all Images currently present as
```
sudo docker images
```

We would get a response similar to these

```
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
my-apache2          latest              0c6c39a1aa67        About an hour ago   132MB
```

pull Apache Offical Image using these command

on Termial,

```
sudo docker pull httpd
```
Then type `sudo docker images` again. We would see httpd at the bottom.
```
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
my-apache2          latest              0c6c39a1aa67        About an hour ago   132MB
httpd               2.4                 d4a07e6ce470        2 weeks ago         132MB
```

Then build pulled Image on Container with

```
sudo docker run -dit --name container-name -p 8080:80 httpd
```

**Extra#7 : Remove Image on a computer**

on Terminal, list all Images currently present as
```
sudo docker images
```
To remove Image, Simply Type `sudo docker rmi [REPOSITORY or IMAGE ID]` i.e.
```
sudo docker rmi my-apache2
```

NEXT : [Docker Image 102 : Useful Docker Command](https://github.com/ido-solutions-official/docker/wiki/Docker-Image-102-:-Useful-Docker-Command)