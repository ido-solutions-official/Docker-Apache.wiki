# Appendix : Understand what was inside pulled Image file
Let's dig a bit deeper in our image. For example, let's take a look at Image from [Advanced Docker Part1](https://github.com/ido-solutions-official/Docker-Apache/wiki/Advanced-Docker-:-Multi-stage-build-Part%231)

on `Dockerfile`
```
FROM python:3.6.8
CMD [ "python"] 
```
`FROM python:3.6.8` : This command pulled Python version 3.6.8 from officially pre-defined Image.

`CMD [ "python"]` : When we access Container, we would able to use `python` command on that Container's Bash

We know that this Image would create Container with Python in it and we need to understand how. We are going see the importance in the next step.
# Understand `FROM python:3.6.8`
Let's see Python Official Docker-Image page here [https://hub.docker.com/_/python](https://hub.docker.com/_/python)

When we run `FROM python:3.6.8`, Docker is smart enough to verify our computer's system ,then go running Image from [3.6.8-stretch (3.6/stretch/Dockerfile)](https://github.com/docker-library/python/blob/b9cb77020447a1ac30f5f1e17f31e534826db7bb/3.6/stretch/Dockerfile) repository.

Some part of Image on github were like these;
```
#
# NOTE: THIS DOCKERFILE IS GENERATED VIA "update.sh"
#
# PLEASE DO NOT EDIT IT DIRECTLY.
#

FROM buildpack-deps:stretch

# ensure local python is preferred over distribution python
ENV PATH /usr/local/bin:$PATH

# http://bugs.python.org/issue19846
# > At the moment, setting "LANG=C" on a Linux system *fundamentally breaks Python 3*, and that's not OK.
ENV LANG C.UTF-8

...
...
...
```
In brief, This Image's just downloaded Linux(Debian), installed some packages using apt, then downloaded and builded Python from source on the system.

# Key takeaway
The Other Images have similar structure. First downloaded Linux, installed some package, then installed rest of the programs. 

To fully avoid compatibility issue, beware that for each Images would use different Linux, e.g. **Alphine or Debian**, as a fundamental. Each Images were also builded with different architecture or structure. 
