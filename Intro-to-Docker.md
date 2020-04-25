# What is Docker ?
Compared to Virtual Machine(VM).
* Docker run on-top of one Host Operating system, Linux, resulting in smaller architecture. If the system was not Linux, it will run on Virtual Linux instead.
* Docker let Admin easily maneuver each Apps in Containerized Applications instead of using Hipervisor.
* Docker introduced the concept of Container and Image
* Still, Docker Container/Image is not like Virtual Machine. Window OS image could not run on Linux host since Linux host does not have .NET architecture.
* In that case, we need to rely on Virtual Machine : [How to install virtual machine](https://github.com/ido-solutions-official/virtualbox_windowserver/wiki)

![Docker vs VM](https://www.docker.com/sites/default/files/d8/2018-11/docker-containerized-and-vm-transparent-bg.png)
_figure 1 Compare Docker Container with Virtual Machine_

# What is inside Docker ?

![Docker arch](https://docs.docker.com/engine/images/architecture.svg)
_figure 2 : Docker Architecture Unit. We could see that Containers and Images are actually running under Docker Daemon, not under Local machine._

Docker Architecture is Server-Client like;
* Server : DOCKER_HOST = (Containers + Images) running under Docker Daemon
* Client : Our Server Computer, executing command to connect to Server i.e. docker build, docker run etc.
* Registry : Original files from somewhere else.

# Why Docker ?
* Environment control : All official Docker has already installed with required packages together with Agent control. Whether We are on Mac,Linux, or Window, say goodbye to tons of bugs when we set up packages and environment.

## NEXT : [How to install Docker](https://github.com/ido-solutions-official/docker/wiki/How-to-Install-Docker)