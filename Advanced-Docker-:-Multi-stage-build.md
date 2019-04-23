Most of the time, our App need to be builded from multiple modules, but we rarely find the images that satisfied with our need.

Fortunately, we could combined modules/packages from multiple images into one image with multi-stage build.

> Multi-stage builds are a new feature requiring **Docker 17.05 or higher** on the daemon and client. Multistage builds are useful to anyone who has struggled to optimize Dockerfiles while keeping them easy to read and maintain.
read more : [docker official](https://docs.docker.com/develop/develop-images/multistage-build/)

# Example : Build (Debian + Python + Apache) images

## Part1 : start from Python - Why? because it is easy.
**Step 1.1** : Create project folder with `Dockerfile`
**Step 1.2** : import Python images;

on Editor, `Dockerfile`, write
```
FROM python:3.6.8
CMD [ "python"] 
```
try build and run this docker image.
## Review on part1
We successfully run Python image, yet how do we use it?