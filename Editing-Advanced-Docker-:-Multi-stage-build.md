Sometimes our App need to be builded from multiple modules or we could not find images with packages we need. Fortunately, We could combined modules/packages from multiple images into one image with multi-stage build

> Multi-stage builds are a new feature requiring **Docker 17.05 or higher** on the daemon and client. Multistage builds are useful to anyone who has struggled to optimize Dockerfiles while keeping them easy to read and maintain.

# Example : Build Debian + Python + Apache images

`docker exec -it <container name> <command>`

`docker-compose run <container name> <command>.` 