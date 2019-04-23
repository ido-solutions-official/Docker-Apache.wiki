# Part 1 :Let's Build [Debian + Python + Apache] Image

Since Docker Deamon was hosted on Linux, The fundamental of every Image will be builded from Linux. Two most popular Linux Image were [Alphine](https://hub.docker.com/_/alpine) and [Debian](https://hub.docker.com/_/debian)

**Remark** : From now on, this guide would ommit sudo. Read instructions here 
## Step1.1 : Start from Linux
Create project folder with `Dockerfile`
```
project
|_ Dockerfile
```
on Editor within `Dockerfile`, Let's imprrt Debian 9 (Stretch);
```
FROM debian:stretch
RUN apt-get update &&\ 
    apt-get install -y locales &&\
    rm -rf /var/lib/apt/lists/* &&\
    localedef -i en_US -c -f UTF-8 -A /usr/share/locale/locale.alias en_US.UTF-8
ENV LANG en_US.utf8
```
cd into the folder, then try building and running this image.

on Terminal,
```
cd project
sudo docker build -t deb .
sudo docker run -dit --name myapp deb
```
Eventually, we would get Image of **Debian 9** running on in Container named **myapp**.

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
It is in `/usr/local/bin`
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