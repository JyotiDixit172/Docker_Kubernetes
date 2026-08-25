here are lot of containerized applications readily available today.

Most organizations have their products containerized & available in public Docker Repositroy called Docker hub.

Docker hub: the most popluar registry, but there are many others too.

other Registry: Google Registry, AWS Registry

Docker Commands

Docker RUN docker run nginx -. run containers from image -> image not present on host -> then Docker hub pulls that Image from Docker Registry -> ONLY done the fist time.

LIST CONTAINERS docker ps -> list all running containers -> basic info: container ID, name of Image, current status, name of container

docker ps -a -> list all containers running or not (all previously stopped or exited container)

STOP & REMOVE
STOP CONTAINER

-> docker stop -> docker ps -> list container -> it won't show the previosuly stopped containers -> docker ps -a -> shows the latest stopped container, which is now in exited state.

REMOVE CONTAINER -> docker rm

REMOVE IMAGES -> docker rmi i.e docker rmi nginx -> make sure no container are running of that image, before attempting to remove the image.

-> stop & delete all dependant conatiners to be able to delete an image.

-> execute docker run -> it will download image if it exists, if not docker pulls it from registry (which is Docker Hub)

KEEP IMAGE DOWNLOADED (NOT RUN): docker pull -> download only, no container starts. or docker run --pull never nginx -> ONLY pull image; same DockerHub rate limit caveat applied here; If you pulling a lot of images, login first.

EXECUTE COMMAND ON RUNNIGN CONTAINER

docker ps: shows running container docker exec: check/see file inside a container i.e docker exec 538d cat/etc/hosts -> this command allows you to debug a configuration, check a bug, run a quick query

DETACH & RE-ATTACH -> run docker image developed for a single web app -> repo: kodekloud/webapp -> runs a simple web-server that listens on Port 8080.
-> docker run kodekloud/simple-webapp

i. runs in foreground: you'll be attached to console/standard out of docker container -> output of web service prints on your screen

-> here terminal is locked: press ctrl + C to stop -> you won't be able to do anything else on the console, other than view the output until this Docker container stops -> you get back to your prompt.

ii. DETACH: Run docker container in detached mode. -> docker run -d kodekloud/simple-webapp; where -d: detached mode; continer runs in background, prompt returns.

-> docker ps command to check running container.

iii. RE-ATTACH: docker attach -> if you're specifying the container ID in any docker command; provide the first few characters alone just enough so it is different from Conatiner-IDs on the host.

-> output: re-attched to the container output