# Advanced Docker : Manually Build Image from Zero
Ever wonder on how other Image was builded ? Let's digging into [Apache Official Docker Image](https://github.com/docker-library/httpd/blob/75e85910d1d9954ea0709960c61517376fc9b254/2.4/Dockerfile)

```
FROM debian:stretch-slim

# add our user and group first to make sure their IDs get assigned consistently, regardless of whatever dependencies get added
#RUN groupadd -r www-data && useradd -r --create-home -g www-data www-data

ENV HTTPD_PREFIX /usr/local/apache2
ENV PATH $HTTPD_PREFIX/bin:$PATH
RUN mkdir -p "$HTTPD_PREFIX" \
	&& chown www-data:www-data "$HTTPD_PREFIX"
WORKDIR $HTTPD_PREFIX

# install httpd runtime dependencies
# https://httpd.apache.org/docs/2.4/install.html#requirements
RUN set -eux; \
	apt-get update; \
	apt-get install -y --no-install-recommends \
		libapr1-dev \
		libaprutil1-dev \
		libaprutil1-ldap \
	; \
	rm -rf /var/lib/apt/lists/*
.
..
...
```

In brief, This Image was builded by installed Linux(Debian), installed some packages, then installed Apache from source.

We could use the same procedure to build our unique Image for our App.

NEXT : [Advanced Docker : Intro to Manually Build Image from Zero Part1](https://github.com/ido-solutions-official/Docker-Apache/wiki/Advanced-Docker-:-Manually-Build-Image-from-Zero-Part1d)