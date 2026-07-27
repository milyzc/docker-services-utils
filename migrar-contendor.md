# Migrar contenedores con volumen

## Alternativa 1 (no funcionò)
https://github.com/ricardobranco777/docker-volumes.sh/blob/master/docker-volumes.sh

```sh
# Stop the container   
docker stop $CONTAINER

# Create a new image   
docker commit $CONTAINER $CONTAINER

# Save image
docker save -o $CONTAINER.tar $CONTAINER

# Save the volumes (use ".tar.gz" if you want compression)
docker-volumes.sh $CONTAINER save $CONTAINER-volumes.tar

# Copy image and volumes to another host
scp $CONTAINER.tar $CONTAINER-volumes.tar $USER@$HOST:

# On the other host:
docker load -i $CONTAINER.tar
docker create --name $CONTAINER [<PREVIOUS CONTAINER OPTIONS>] $CONTAINER

# Load the volumes
docker-volumes.sh $CONTAINER load $CONTAINER-volumes.tar

# Start container
docker start $CONTAINER

```


## Alternativa 2

```sh
# On the source host:
$ docker save my_container > my_container.tar

# Copy the tar archive to the target host using scp:
$ scp my_container.tar user@target_host:~

# On the target host:
$ docker load -i my_container.tar

# Create a new container from the image:
$ docker run -d --name my_new_container my_container
```