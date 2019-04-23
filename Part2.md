## Introducing new command : docker exec
try building and running Python images from above example part1, for example, we would get Image;
```
REPOSITORY          TAG                 IMAGE ID            CREATED             SIZE
python              latest              c750bf235897        About an hour ago   924MB
```
and running in Container `myapp` we will get;
```
CONTAINER ID        IMAGE               COMMAND             CREATED             STATUS              PORTS               NAMES
b3d35ba13261        python              "python"            17 seconds ago      Up 17 seconds                           myapp
```
on Terminal, try running this command
```
sudo docker exec -it myapp /bin/bash/
```
and we will get access to the Container

```
root@b3d35ba13261:/# 
```
try checking Python version
```
root@b3d35ba13261:/# python --version
Python 3.6.8
```

Cheers !! Our Python is here. 
To exit Container simply press `Crtl+d` on our keyboard.

