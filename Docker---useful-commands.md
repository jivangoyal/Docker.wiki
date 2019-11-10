List all active containers

`docker ps `

List all containers

`docker ps -a`

List ContainerId of all containers

`docker ps -a -q`

Remove all stopped containers

`docker rm $(docker ps -a -q)`

Remove all stopped containers and their volumes


`docker rm -v $(docker ps -a -q)`

Remove a container and selectively remove volumes

`docker create -v awesome:/foo -v /bar --name hello redis`

In this example, the volume for /foo will remain intact, but the volume for /bar will be removed. The same behaviour holds for volumes inherited with --volumes-from.

Stop / remove all Docker containers

`docker stop $(docker ps -a -q)`

`docker rm $(docker ps -a -q)`

Reference: https://www.digitalocean.com/community/tutorials/how-to-remove-docker-images-containers-and-volumes

# Purging All Unused or Dangling Images, Containers, Volumes, and Networks
Docker provides a single command that will clean up any resources — images, containers, volumes, and networks — that are dangling (not associated with a container):

`docker system prune`

To additionally remove any stopped containers and all unused images (not just dangling images), add the -a flag to the command:

`docker system prune -a`

Arguments can be passed to the script using any of the following forms:

`-a argument`
`--arg argument`
`--arg=argument`
Each argument passed must be prefixed in this way, e.g.

    `docker run -t --rm \`

    `-v $(pwd -P)/foo.sh:/tmp/dexec/build/foo.sh \`

    `dexec/lang-bash foo.sh \`

    `--arg='hello world' \`

    `--arg=foo \`

    `--arg=bar`


how do I run commands on an existing container

`docker exec -it 0 bash`