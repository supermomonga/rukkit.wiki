
## Build docker image and run container

1. `cd /path_to_rukkit`
2. `docker build -t rukkit ./`
3. ```docker run -i -t -v `pwd`:/rukkit rukkit```
4. now you are in the container and ran bash.

## Build rukkit jar file at _bash inside docker container_

1. `cd /rukkit`
2. `lein uberjar`

## Run craftbukkit at _bash inside docker container_

1. `craftbukkit`