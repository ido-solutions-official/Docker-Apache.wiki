Most of the time, our App need to be builded from multiple modules, but we rarely find the images that satisfied with our need.

Fortunately, we could combined modules/packages from multiple images into one image with multi-stage build.

> Multi-stage builds are a new feature requiring **Docker 17.05 or higher** on the daemon and client. Multistage builds are useful to anyone who has struggled to optimize Dockerfiles while keeping them easy to read and maintain.

read more : [docker official](https://docs.docker.com/develop/develop-images/multistage-build/)

# Example : Build (Debian + Python + Apache) images

## Part1 : start from Python 3.6.8
**Step 1.1** : Create project folder with `Dockerfile`
```
project
|_ Dockerfile
```

**Step 1.2** : import Python images;

on Editor, `Dockerfile`, write
```
FROM python:3.6.8
CMD [ "python"] 
```
cd into the folder, then try building and running this image.

on Terminal,
```
cd project
sudo docker build -t python .
sudo docker run -dit --name myapp python
```
## Review on part1
If we try to check Python version in Terminal, it will only display Python installed on our computer. Where is our Python images then ?
```
ido@ido-ubuntu:~$ python3 --version
Python 3.6.7
```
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


NEXT : [Part2](https://github.com/ido-solutions-official/Docker-Apache/wiki/Advanced-Docker-:-Multi-stage-build-Part%232)

