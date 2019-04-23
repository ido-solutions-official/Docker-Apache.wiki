Most of the time, our App need to be builded from multiple modules, but we rarely find Image that satisfied our need.

Fortunately, we could combined modules from the same architecture Images into one Image with multi-stage build.

> Multi-stage builds are a new feature requiring **Docker 17.05 or higher** on the daemon and client. Multistage builds are useful to anyone who has struggled to optimize Dockerfiles while keeping them easy to read and maintain.

read more : [docker official](https://docs.docker.com/develop/develop-images/multistage-build/)

# Example : Build (Debian + Python + Apache) Images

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
Eventually, we would get Image of *Python 3.6.8* running on *Debian* in Container