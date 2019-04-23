# What is Docker ?
Compared to Virtual Machine(VM), Docker is about Images and Containers
![Docker vs VM](https://www.docker.com/sites/default/files/d8/2018-11/docker-containerized-and-vm-transparent-bg.png)
_figure 1 Compare Docker Container with Virtual Machine_

## Let's review Docker Architecture again.

![Docker arch](https://docs.docker.com/engine/images/architecture.svg)
_figure 1 : One Docker Architecture. We could see that Containers and Images actually running under Docker Daemon, not under Local machine._

Because Docker Architecture is Server-Client like;
* Server : DOCKER_HOST = Containers + Images running under Docker Daemon
* Client : Our computer, execute command to connect to Server i.e. docker build, docker run etc.
* Registry : Original files from somewhere else. in our case, Python was downloaded from **https://www.python.org**

## Introducing new command : docker exec
try building and running Python images from above example part1, for example, we would get Image;
```
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
python              latest              c750bf235897        About an hour ago   924MB
```
and running in Container `myapp` we will get;
```
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
b3d35ba13261        python              "python"            17 seconds ago      Up 17 seconds                           myapp
```
on Terminal, try running this command
```
sudo docker exec -it myapp /bin/bash/
```
and we will get access to the Container

```
root@b3d35ba13261:/# 
```
try checking Python version
```
root@b3d35ba13261:/# python --version
Python 3.6.8
```

Cheers !! Our Python is here. 
To exit Container simply press `Crtl+d` on our keyboard.

## Benefit with docker
* Environment control : All official Docker has already come with required packages together with Agent control. Whether We are on Mac,Linux, or Window, say goodbye to tons of bugs when we set up program and environment

## NEXT : [How to install Docker](https://github.com/ido-solutions-official/docker/wiki/How-to-Install-Docker)