Docker - introduction

# Docker volumes

```bash
docker volume ls
```

***Replace volume ID with your own***
```bash
docker container run -d --name <container> -v <volume_id>:/data nginx-test
```
***View the volume content***
```bash
docker container exec <container> -lhat /data
```

## Create a volume

```bash
docker volume create <volume_name>
```

```bash
docker container run -d --name <container_name> -v <volume_name>:/data --network <network_name> <container> 
```

```bash
docker volume inspect <volume_name>
```

```bash
docker volume prune 
```


