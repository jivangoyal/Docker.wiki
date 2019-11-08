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