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


# Docker Machine

## Biggest strength
* provide interfaces to several public cloud providers:
 * Amazon Web Services
 * Microsoft Azure
 * DigitalOcean
 * Exoscale
 * Coogle Compute Engine
 * Rackspace
 * IBM SoftLayer
* Self-hosted VM/Cloud platforms
 * Microsoft Hyper-V
 * OpenStack
 * VMmare vSphere
* Locally hosted hypervisiors
 * Oracle VirtualBox
 * VMmare Fusion
 * VMmare Workstation

### Deploying local Docker hosts with Docker Machine
```bash
docker-machine create --driver virtualbox docker-local
```
```bash
docker-machine env docker-local
```
```bash
docker-machine ls
```
```bash
docker-machine ssh docker-local
```
```bash
docker-machine ip docker-local
```

