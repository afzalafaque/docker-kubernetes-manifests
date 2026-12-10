# Docker commands, networks and volumes

## Common commands

```bash
docker --version
docker info
docker images
docker pull nginx
docker ps
docker ps -a
docker run --rm hello-world
docker stop CONTAINER_ID
docker start CONTAINER_ID
docker logs CONTAINER_ID
docker exec -it CONTAINER_ID sh
docker rm CONTAINER_ID
docker rmi IMAGE_ID
```

Use `docker system prune` carefully. Adding `-a` removes all unused images; adding `--volumes` can remove unused volumes and their data. Review what will be deleted before confirming.

## Port mapping

A container port is not automatically exposed to the host. Publish it with `-p HOST_PORT:CONTAINER_PORT`:

```bash
docker run -d --name web -p 8080:80 nginx
```

Then test `http://localhost:8080/`. The host and container port numbers do not need to match.

## Docker networks

Docker has built-in `bridge`, `host` and `none` network drivers. User-defined bridge networks are useful for communication between standalone containers. Overlay networking is commonly used with multi-host orchestration; macvlan can attach containers to a physical network.

```bash
docker network ls
docker network create app-network
docker network inspect app-network
docker run -d --name web --network app-network nginx
docker network rm app-network
```

## Docker volumes

Volumes persist data outside a container's writable layer.

```bash
docker volume ls
docker volume create mysql-data
docker volume inspect mysql-data
docker volume rm mysql-data
```

A bind mount maps a host path into a container, for example `-v ./data:/var/lib/mysql`. Protect the host directory and back up persistent data.

## Docker Swarm training commands

The handout covers `docker swarm init`, `docker swarm join-token worker`, `docker service create`, `docker service ls`, `docker service scale`, `docker service ps` and `docker service rm`.

Do not put actual Swarm join tokens in this repository. Generate tokens in the lab and pass them securely to worker nodes. The handout's example token is deliberately not reproduced here.
