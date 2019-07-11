## Continue from : [Part 1](https://github.com/ido-solutions-official/Docker-Apache/wiki/Advanced-Docker-:-Manually-Build-Image-from-Zero-Part1)

# Part2 : Add Python to Debian from source

**step 2.1** : Add essential packages on our Debian

edit our `Dockerfile` by adding essential packages as followings

```
FROM debian:stretch
RUN apt-get update &&\ 
    apt-get install -y locales &&\
    rm -rf /var/lib/apt/lists/* &&\
    localedef -i en_US -c -f UTF-8 -A /usr/share/locale/locale.alias en_US.UTF-8
ENV LANG en_US.utf8

# install essential pakages
RUN apt-get update &&\
    apt-get install -y -qq --no-install-recommends --fix-missing \
	    build-essential wget tk-dev gcc make ca-certificates \
            libssl-dev libpcre3 libpcre3-dev libapr1 libapr1-dev \
            libaprutil1 libaprutil1-dev liblua5.3 liblua5.3-dev libffi-dev;
.
..
...
```
**step 2.2** : Add Python on our Debian

continue from **step 2.1**, add the following lines to our `Dockerfiles`

```
.
..
...
ENV PYTHON_VERSION 3.6.8
RUN set -ex \
        mkdir -p /tmp &&\
        wget -O /tmp/python.tar.gz "https://www.python.org/ftp/python/${PYTHON_VERSION%%[a-z]*}/Python-$PYTHON_VERSION.tgz" &&\
        tar -zxvf /tmp/python.tar.gz &&\
        rm /tmp/python.tar.gz &&\
        cd Python-$PYTHON_VERSION &&\
        gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)" &&\
        ./configure \
		--build="$gnuArch" \
		--enable-loadable-sqlite-extensions \
		--enable-shared \
		--with-system-expat \
		--with-system-ffi \
		--without-ensurepip \
        &&\
        make -j "$(nproc)" &&\
        make install &&\
	ldconfig &&\
        cd .. &&\
        rm -rf /tmp &&\
        rm -rf Python-$PYTHON_VERSION

ENV PYTHON_PIP_VERSION 19.0.3

# install pip
RUN set -ex; \
	mkdir -p /tmp &&\
	wget -O /tmp/get-pip.py 'https://bootstrap.pypa.io/get-pip.py' &&\
	python3 /tmp/get-pip.py \
		--disable-pip-version-check \
		--no-cache-dir \
		"pip==$PYTHON_PIP_VERSION" \
	&&\
	rm -rf /tmp
.
..
...
```

Now we have Debian with Python+pip installed.

## NEXT : [Part 3](https://github.com/ido-solutions-official/Docker-Apache/wiki/Advanced-Docker-:-Manually-Build-Image-from-Zero-Part3)