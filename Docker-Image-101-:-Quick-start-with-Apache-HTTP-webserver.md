## Continue from [How to Install Docker](https://github.com/ido-solutions-official/docker/wiki/How-to-Install-Docker)

[Credit : Offical Apache Docker page](https://hub.docker.com/_/httpd)

We are going to install Apache Webserver using Docker. [If you are interested, see more instructions on how to install Apache without docker here.](https://www.digitalocean.com/community/tutorials/how-to-install-the-apache-web-server-on-ubuntu-18-04)

# What is Apache HTTP Webserver ?
![Apache HTTP](https://raw.githubusercontent.com/docker-library/docs/8e367edd887f5fe876890a0ab4d08806527a1571/httpd/logo.png)

Form Wikipedia;
> The Apache HTTP Server, colloquially called Apache, is a Web server application notable for playing a key role in the initial growth of the World Wide Web. Originally based on the NCSA HTTPd server, development of Apache began in early 1995 after work on the NCSA code stalled. Apache quickly overtook NCSA HTTPd as the dominant HTTP server, and has remained the most popular HTTP server in use since April 1996.

Read more on [Apache Official site](https://httpd.apache.org/)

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

# Where is our Apache ?
With Ubuntu, we could macigally visit [http://localhost:8080/](http://localhost:8080/) to see Apache running; However, Apache itself is not on Local Computer due to [Docker Architecture](https://github.com/ido-solutions-official/Docker-Apache/wiki/Intro-to-Docker#what-is-inside-docker-)

To access container, try running;

On Terminal,
```
sudo docker exec -it my-apache2 /bin/bash
```
we would gain access to Container as
```
root@1cdd87b39ea2:/# 
```
`cd` to subfolder `/usr/local` and we would see `apache2` folder there

## NEXT : [Docker Image 102 : Useful Docker Command](https://github.com/ido-solutions-official/docker/wiki/Docker-Image-102-:-Useful-Docker-Command)