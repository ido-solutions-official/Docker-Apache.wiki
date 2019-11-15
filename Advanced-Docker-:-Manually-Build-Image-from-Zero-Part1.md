## Continue from : [Intro](https://github.com/ido-solutions-official/Docker-Apache/wiki/Advanced-Docker-:-Intro-to-Manually-Build-Image-from-Zero)

# Part 1 :Let's Build [Debian + Python + Apache] Image

Since Docker Deamon was hosted on Linux, The fundamental of every Image will be builded from Linux. Two most popular Linux Images were [Alphine](https://hub.docker.com/_/alpine) and [Debian](https://hub.docker.com/_/debian)

**Remark** : From now on, this guide would omit sudo. Read more on [Docker without sudo](https://github.com/ido-solutions-official/Docker-Apache/wiki/Appendix-:-Docker-without-sudo)

## Start from Linux
**Step 1.1** : Create project folder with `Dockerfile`
```
project
|_ Dockerfile
```
on Editor within `Dockerfile`, Let's import Debian 9 (Stretch);
```
FROM debian:stretch
RUN apt-get update &&\ 
    apt-get install -y locales &&\
    rm -rf /var/lib/apt/lists/* &&\
    localedef -i en_US -c -f UTF-8 -A /usr/share/locale/locale.alias en_US.UTF-8
ENV LANG en_US.utf8
```
**Step 1.2** : cd into the folder, then try building and running this image. We give this image's name __deb__

on Terminal,
```
cd project
docker build -t deb .
docker run -dit --name myapp deb
```
Eventually, we would get Image of **Debian 9** running on in Container named **myapp**.

> Remember, [Docker Container and Image run on Docker Daemon not Local machine](https://github.com/ido-solutions-official/Docker-Apache/wiki/Intro-to-Docker#what-is-inside-docker-)

After building and running Debian Images from above example, 
try listing all images using `sudo docker ps` on terminal, 
we will get Image details as following;
```
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
deb                 latest              f2f428f70a69        48 seconds ago      117MB
debian              stretch             2d337f242f07        3 weeks ago         101MB
```
with Container as following;
```
CONTAINER ID        IMAGE               COMMAND             CREATED              STATUS              PORTS               NAMES
ebfbe48b80d3        deb                 "bash"              About a minute ago   Up About a minute                       myapp
```

**Step 1.3** : get access to Container

on Terminal, try running this command

```
docker exec -it myapp /bin/bash
```

and we will gain access to the Container

```
root@ebfbe48b80d3:/#
```

**Step 1.4** : try checking Linux version by running `cat /etc/os-release`

On Terminal,
```
root@ebfbe48b80d3:/usr/local# cat /etc/os-release
PRETTY_NAME="Debian GNU/Linux 9 (stretch)"
NAME="Debian GNU/Linux"
VERSION_ID="9"
VERSION="9 (stretch)"
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"
```
However, our Debian still lacks essential packages i.e. `wget`
```
root@ebfbe48b80d3:/usr/local/bin# wget
bash: wget: command not found
```
We have to manually install other packages by ourselves. Still, we will do it in `Dockerfile` in **Part2**

## NEXT :[Part 2](https://github.com/ido-solutions-official/Docker-Apache/wiki/Advanced-Docker-:-Manually-Build-Image-from-Zero-Part2)