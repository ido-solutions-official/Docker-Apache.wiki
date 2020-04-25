## Continue from [Intro to Docker](https://github.com/ido-solutions-official/docker/wiki/Intro-to-Docker)

### Remarks
This tutorial with cover docker Community Edition(CE). For docker Enterprise Edition(EE),please follow the official guide on [Docker Docs Enterprise Edition](https://docs.docker.com/ee/supported-platforms/)

# Community Version
## Linux
### Ubuntu 
* Os : Bionic 18.04 (LTS)
* Arch : x86_64

**Step#1** : Remove Older version(if you have any.)
open terminal then type

```
sudo apt-get remove docker docker-engine docker.io containerd runc
```

**Step#2** : Install Required packages(with apt)
on terminal
```
sudo apt-get update
sudo apt-get install apt-transport-https ca-certificates curl gnupg-agent software-properties-common
```

**Step#3** : Add Docker’s official GPG key
on terminal
```
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
```
Verify that you have the right key by seraching fingerprint ending with **0EBFCD88**
```
sudo apt-key fingerprint 0EBFCD88
```
and getting this response
```
pub   rsa4096 2017-02-22 [SCEA]
      9DC8 5822 9FC7 DD38 854A  E2D8 8D81 803C 0EBF CD88
uid           [ unknown] Docker Release (CE deb) <docker@docker.com>
sub   rsa4096 2017-02-22 [S]

```
**Step#4** : Clone the stable repository
```
sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable"
```

**Step#5** : Update apt-key and install docker-apt
```
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io
```

**Step#6** : Verify docker have successfully installed
```
sudo docker run hello-world
```

and got these response;

```
Unable to find image 'hello-world:latest' locally
latest: Pulling from library/hello-world
1b930d010525: Pull complete 
Digest: sha256:92695bc579f31df7a63da6922075d0666e565ceccad16b59c3374d2cf4e8e50e
Status: Downloaded newer image for hello-world:latest

Hello from Docker!
This message shows that your installation appears to be working correctly.

To generate this message, Docker took the following steps:
 1. The Docker client contacted the Docker daemon.
 2. The Docker daemon pulled the "hello-world" image from the Docker Hub.
    (amd64)
 3. The Docker daemon created a new container from that image which runs the
    executable that produces the output you are currently reading.
 4. The Docker daemon streamed that output to the Docker client, which sent it
    to your terminal.

To try something more ambitious, you can run an Ubuntu container with:
 $ docker run -it ubuntu bash

Share images, automate workflows, and more with a free Docker ID:
 https://hub.docker.com/

For more examples and ideas, visit:
 https://docs.docker.com/get-started/
```
### Mac
Just go grab official `.dmg` here : [MAC Offical Docker .dmg](https://docs.docker.com/v17.12/docker-for-mac/install/#what-to-know-before-you-install)

### Window
Just go grab official `.exe` here : [Window Offical Docker .exe](https://docs.docker.com/v17.12/docker-for-windows/install/#download-docker-for-windows)

# Enterprise Versions
Coming soon

## NEXT : [Docker image 101 : Quick start with Apache webserver](https://github.com/ido-solutions-official/Apache-on-Docker/wiki/Docker-Image-101-:-Quick-start-with-Apache-HTTP-webserver)