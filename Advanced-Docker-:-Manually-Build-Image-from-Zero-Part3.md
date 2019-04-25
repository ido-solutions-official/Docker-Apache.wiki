## Continue from : [Part2](https://github.com/ido-solutions-official/Docker-Apache/wiki/Advanced-Docker-:-Manually-Build-Image-from-Zero-Part2)

# Part 3 Install Apache Webserver 

**Step3.1** Add Apache Webserver

on Editor, open `Dockerfile`, then add these lines

```
.
..
...
# add Apache Webserver
ENV HTTPD_PREFIX /usr/local/apache2
ENV HTTPD_VERSION 2.4.39
ENV PATH $HTTPD_PREFIX/bin:$PATH

RUN set -ex; \
        rm -rf /var/lib/apt/lists/* &&\
        mkdir -p /tmp &&\
        wget -O /tmp/httpd.tar.gz https://www-eu.apache.org/dist//httpd/httpd-$HTTPD_VERSION.tar.gz &&\
        tar -zxvf /tmp/httpd.tar.gz &&\
        rm /tmp/httpd.tar.gz &&\
        cd httpd-$HTTPD_VERSION &&\
        gnuArch="$(dpkg-architecture --query DEB_BUILD_GNU_TYPE)" &&\
        ./configure \
	    --build="$gnuArch" \
	    --prefix="$HTTPD_PREFIX" \
	    --enable-mods-shared=reallyall \
	    --enable-mpms-shared=all \
            --enable-ldap=shared \
            --enable-lua=shared \
            --with-port=80 \
        &&\
        make -j "$(nproc)" &&\
        make install &&\
        cd .. &&\
        rm -rf /tmp &&\
        rm -rf httpd-$HTTPD_VERSION &&\
	sed -ri \
		-e 's!^(\s*CustomLog)\s+\S+!\1 /proc/self/fd/1!g' \
		-e 's!^(\s*ErrorLog)\s+\S+!\1 /proc/self/fd/2!g' \
		-e 's!^(\s*TransferLog)\s+\S+!\1 /proc/self/fd/1!g' \
		"$HTTPD_PREFIX/conf/httpd.conf" \
		"$HTTPD_PREFIX/conf/extra/httpd-ssl.conf" \
	&&\
        httpd -v;

EXPOSE 80

# copy files from Local machine into Containe
COPY ./index.html /usr/local/apache2/htdocs/

#Start server when run Container
ENTRYPOINT ["httpd", "-D", "FOREGROUND", "-e", "info"]
.
..
...
```
**Step3.2** Prepare `index.html`

inside `project` folder, create simple `index.html` i.e.
```
<!DOCTYPE html>
<html>
<head>
  <title>This is running by Apache</title>
</head>
<body>
Hello World!! served by Apache
</body>
</html>
```

Eventually, our folder will structured like this

```
project
|_Dockerfile
|_index.html
```

We have got everthing in our hands now. Try building and running our Image,

On Terminal;
```
docker build -t ver1 .
docker run -dit --name Debian-Python-Apache -p 127.0.0.1:8080:80 ver1
```
Open a browser e.g. Chrome on the computer, we would see Apache Webserver flawlessly running at `127.0.0.1:8080` or `llocalhost:8080`. If we have `curl` installed, we could try running
```
curl -I 127.0.0.1:8080
```
to verify and get response from Apache Webserver on Docker like this

```
HTTP/1.1 200 OK
Date: Thu, 25 Apr 2019 04:37:28 GMT
Server: Apache/2.4.39 (Unix)
Last-Modified: Wed, 24 Apr 2019 10:29:52 GMT
ETag: "69-587442e8be800"
Accept-Ranges: bytes
Content-Length: 105
Content-Type: text/html
```

Let's go a bit further in the next part. we would build Python Web App by installing `Flask`, a Python package, and `mod_wsgi`, a package helped Python running on Apache.

## NEXT : [Part 4](https://github.com/ido-solutions-official/Docker-Apache/wiki/Advanced-Docker-:-Manually-Build-Image-from-Zero-Part4)
