#Initial Setup
##Docker
###Fedora 21
Update **/etc/sysconfig/docker-network** with:
* `DOCKER_NETWORK_OPTIONS=-H tcp://0.0.0.0:2375 -H unix:///var/run/docker.sock`


