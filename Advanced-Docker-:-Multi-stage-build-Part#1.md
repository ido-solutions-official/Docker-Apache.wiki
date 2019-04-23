Most of the time, our App need to be builded from multiple modules, but we rarely find Image that satisfied our need.

Fortunately, we could combined modules from the same architecture Images into one Image with multi-stage build.

> Multi-stage builds are a new feature requiring **Docker 17.05 or higher** on the daemon and client. Multistage builds are useful to anyone who has struggled to optimize Dockerfiles while keeping them easy to read and maintain.

read more : [docker official](https://docs.docker.com/develop/develop-images/multistage-build/)

# Example : Build (Debian + Python + Apache) Images

# Part1 : Start from Python 3.6.8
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
Eventually, we would get Image of **Python 3.6.8** running on **Debian** in Container.

Remember, [Docker Container and Image run on Docker Daemon not Local machine](https://github.com/ido-solutions-official/Docker-Apache/wiki/Intro-to-Docker#what-is-inside-docker-)

After building and running Python images from above example part1, for example, we will get;
```
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
python              latest              c750bf235897        About an hour ago   924MB
```
then running in Container `myapp` we will get;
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
# Where is our Python ?
Usually, Most Image will put installed package file in `/usr/local/` or `/usr/local/bin`
```
root@b3d35ba13261:/usr/local/bin# ls
2to3		  idle3    pydoc	  python3	    python3.6m-config
2to3-3.6	  idle3.6  pydoc3	  python3-config    pyvenv
easy_install	  pip	   pydoc3.6	  python3.6	    pyvenv-3.6
easy_install-3.6  pip3	   python	  python3.6-config  wheel
idle		  pip3.6   python-config  python3.6m
root@b3d35ba13261:/usr/local/bin# 
```

NEXT : Part2