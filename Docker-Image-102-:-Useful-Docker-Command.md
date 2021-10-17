# Docker Image 102 : Useful Docker Command
## Continue from [Docker Image 101 : Quick start with Apache webserver](https://github.com/ido-solutions-official/docker/wiki/Docker-Image-101-:-Quick-start-with-Apache-webserver)
**#1 : List currently Running Container**

on Terminal
```
sudo docker ps
```
From Apache's example, We would get response similar to these

```
CONTAINER ID        IMAGE               COMMAND              CREATED             STATUS              PORTS                  NAMES
1cdd87b39ea2        my-apache2          "httpd-foreground"   6 minutes ago       Up 6 minutes        0.0.0.0:8080->80/tcp   my-running-app

```

**#2 : Stop Running Container**

on Terminal, using `[CONTAINERID or NAMES]` as input
```
sudo docker stop my-running-app

or

sudo docker stop 1cdd87b39ea2

```
***
**On Linux(i.e. Ubuntu)** ,please verify that **Apparmour** is protecting our Container or not by running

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
if it does protect our Container like in a response, We must temporary turn it off before stop/kill our Container by

on Terminal
```
sudo systemctl disable apparmor.service --now
sudo service apparmor teardown
```
Then We should be able to stop/kill Container now.

on aws disable `docker-default` profile

```
aa-disable /etc/apparmor.d/docker-default
```
***

**#3 : Restart the Stopped Container**

on Terminal, list all Containers by
```
sudo docker ps -a
```

To restart, using `[CONTAINERID or NAMES]` as input, simply type:
```
sudo docker restart my-running-app
```

**#4 : Remove whole Container**

on Terminal, list all containers by
```
sudo docker ps -a
```

To remove, using `[CONTAINERID or NAMES]` as input, simply type:

```
sudo docker rm my-running-app
```
,or remove all Containers

```
sudo docker rm $(sudo docker ps -a -q)
```

**#5 : List all Image on a computer**

on Terminal, list all Images currently present as
```
sudo docker images
```

We would get a response similar to these

```
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
my-apache2          latest              0c6c39a1aa67        About an hour ago   132MB
httpd               2.4                 d4a07e6ce470        2 weeks ago         132MB
```

**#6 : Too lazy to build Image, just use `docker pull` to get Image**

Pull Apache Offical Image using these command

on Termial,

```
sudo docker pull httpd
```
Then type `sudo docker images` again. We would see httpd at the bottom.
```
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
my-apache2          latest              0c6c39a1aa67        About an hour ago   132MB
httpd               2.4                 d4a07e6ce470        2 weeks ago         132MB
httpd               2.4                 d4a07e6ce470        2 weeks ago         132MB
```

Then run pulled Image on new Container with

```
sudo docker run -dit --name new-container -p 8080:80 httpd
```

**#7 : Remove Image on a computer**

on Terminal, list all Images currently present as
```
sudo docker images
```
To remove Image, Simply Type `sudo docker rmi [REPOSITORY or IMAGE ID]` i.e.
```
sudo docker rmi my-apache2
```
To remove all Image
```
sudo docker rmi $(sudo docker images -a -q)
```
