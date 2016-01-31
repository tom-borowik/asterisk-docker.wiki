### Remove old container
docker rm \`docker ps --no-trunc -aq\`

### Remove dangling images
docker rmi -f $(docker images --filter "dangling=true" -q)

### Attach to existing container
docker exec -it {container_name} /bin/bash 
