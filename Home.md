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

#A Note On JSON
I left a comment about case sensitive json (docker would ignore **cmd**, a command has to be **Cmd**) [here](https://github.com/dataember/docker-client/blob/352fea0517740bb6e3926dd24ef16c82fd9f8887/src/Docker/Container.hs#L72-75). Turns out case sensitivity is part of the [JSON-RPC 2.0](http://www.jsonrpc.org/specification) specification:

> All member names exchanged between the Client and the Server that are considered for matching of any kind should be considered to be case-sensitive. The terms function, method, and procedure can be assumed to be interchangeable.