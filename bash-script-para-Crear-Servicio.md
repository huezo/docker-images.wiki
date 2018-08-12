
`nano -c servicecreate.sh`

`bash servicecreate.sh apache2service`



```
#!/bin/bash

servicionombre=$1
nombredeimagen=huezohuezo1990/apache2
versiondeimagen=latest
replicas=1




### Create and Run containers
### --mount type=bind,source=/home/data,target=/var/www/html/ \


docker volume create $1

docker service create --name $servicionombre \
 --restart-condition on-failure \
 --mount type=volume,source=$1,target=/var/www/html/ \
 --limit-memory 2G \
 --publish 8080:80 \
 --network bridge \
 --update-delay 20s \
 --update-parallelism 1 \
 --replicas $replicas \
 $nombredeimagen:$versiondeimagen


```




