```
cd ~/src/github/docker/nginx/
docker run --name nginx-container -it -p 80:80 -d nginx:alpine
curl 127.0.0.1:80
```
---

```
cd ~/src/github/docker/nginx/nginx-with-content/
./build ng1 ng1
./build ng2 ng2
```

---
# Tips
## Docker stop all
```
docker stop $(docker ps -q)
```
## Docker remove all containers
```
docker rm $(docker ps -a -q)
```
# Conflict
### The container name "<container_name>" is already in use by container <container_id>

```
docker rm <container_name>
```