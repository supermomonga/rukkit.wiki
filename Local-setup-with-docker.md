
## Build docker image and run container

1. `docker build -t rukkit ./`
2. ```docker run -i -t -v `pwd`:/rukkit rukkit```

## Build rukkit jar file

1. `cd /rukkit`
2. `lein uberjar`

## Run craftbukkit

1. `craftbukkit`