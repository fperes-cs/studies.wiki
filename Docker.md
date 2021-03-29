NAT:
```
-p host:container
-P assign random port to host
```

Use host network directly:
```
--network host
```

Storage:
```
-v host_dir:container_dir
```

Example:
```
docker run --network host -d -v ~/dockerdata/mysql:/var/lib/mysql -e MYSQL_ALLOW_EMPTY_PASSWORD=yes mysql
```
- -d: run in background
- -e: environment variables

## Commands:
### Misc
- console output of a docker container:
```
docker logs container_name_or_hash
```
use -f option to keep the log open and up to date when the container is running.

- build image from the directory of the Dockerfile
```
docker build -t tag_name
```
- shell into a running docker container
```
docker exec -it container_name bash
```
### Containers
- kill all running docker containers:
```
docker kill $(docker ps -q)
```
(-q is quiet: display only hashes)


- delete all stopped docker containers
```
docker rm $(docker ps -a -q)
```

### Images
- remove an image
```
docker rmi image_name
```
- delete untagged images
```
docker rmi $(docker images -q -f dangling=true)
```
A `latest` image can be updated to even newer image, the older `latest` will not be tagged `latest` anymore, in fact it will have no tags anymore. This command clean all those untagged (a.k.a. dangling) images.

(option -f is filter: here filter according to `dangling=true`)

- delete all images
```
docker rmi $(docker images -q)
```
### Volumes
- remove all dangling volumes (i.e. a volume not attached to any container)
```
docker volume rm $(docker volume ls -f dangling=true -q)
```

cf [this repository for docker cheat sheet for spring developers](https://springframework.guru/docker-cheat-sheet-for-spring-devlopers/)