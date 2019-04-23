Credit : [Ask Ubuntu](https://askubuntu.com/questions/477551/how-can-i-use-docker-without-sudo)

# Docker without sudo(Linux)

Add the docker group if it doesn't already exist:

```
sudo groupadd docker
```

Add the connected user "$USER" to the docker group. Change the user name to match your preferred user if you do not want to use your current user:

```
sudo gpasswd -a $USER docker
```

Finally either do  
```
newgrp docker
``` 

or `restart` your computer to activate the changes to groups.


***

try running;
```
docker run hello-world
```

to check if you can run docker without sudo.