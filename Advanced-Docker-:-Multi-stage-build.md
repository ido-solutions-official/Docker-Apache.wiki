Most of the time, our App need to be builded from multiple modules, but we rarely find the images that satisfied with our need.

Fortunately, we could combined modules/packages from multiple images into one image with multi-stage build.

> Multi-stage builds are a new feature requiring **Docker 17.05 or higher** on the daemon and client. Multistage builds are useful to anyone who has struggled to optimize Dockerfiles while keeping them easy to read and maintain.
read more : [docker official](https://docs.docker.com/develop/develop-images/multistage-build/)

# Example : Build Debian + Python + Apache images

`docker exec -it <container name> <command>`

`docker-compose run <container name> <command>.` 