```
cd ~/src/github/docker/nginx/
docker run --name nginx-container -it -p 80:80 -d nginx:alpine
```
---

# Conflict
## The container name "<container_name>" is already in use by container <container_id>
```
docker rm <container_name>
```