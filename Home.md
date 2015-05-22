#Initial Setup
##Docker
###Fedora 21
Update **/etc/sysconfig/docker-network** with:
* `DOCKER_NETWORK_OPTIONS=-H tcp://0.0.0.0:2375 -H unix:///var/run/docker.sock`

Update firewall rules to allow port 2375 access from within containers on the host:
* `sudo firewall-cmd --zone=public --add-port=2375/tcp --permanent`
* `sudo firewall-cmd --reload`

After reloading the firewall you should restart the docker daemon (it seems like the settings for NAT get lost on a firewall reload, I will investigate):
* `sudo systemctl restart docker.service`
