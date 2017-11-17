This document describes how to build and run Intel Chainer Docker image.

we provide Dockerfile for python2 and python3, respectively. Users can build Intel Chainer Docker themselves by using the specific Dockerfile. Take python2 as an example, detailed steps are as below:

* how to build Intel Chainer Docker image
 
   `$ cd docker/python2`

   `$ sudo docker build --build-arg http_proxy=http://proxy-addr:proxy-port/ --build-arg https_proxy=https://proxy-addr:proxy-port/ -t chainer:cpu .`
  
* how to run Intel Chainer Docker image
 
   `$ sudo docker images`

   `$ sudo docker run -it chainer:cpu /bin/bash`


* how to solve docker container proxy issue

  users need to update proxy setting as below if they build/run docker behind a HTTP proxy:

   `$ mkdir -p /etc/systemd/system/docker.service.d`

   `$ sudo vi /etc/systemd/system/docker.service.d/http-proxy.conf`

  add below content:

   > [Service]
   > Environment="HTTP_PROXY=http://[proxy-addr]:[proxy-port]/"

   if users are behind an HTTPS proxy server, they need to create a file called /etc/systemd/system/docker.service.d/https-proxy.conf and add the HTTPS_PROXY environment variable as below:

   > [Service]
   > Environment="HTTPS_PROXY=https://[proxy-addr]:[proxy-port]/"

   and then update configuration and restart the docker service:

   `$ systemctl daemon-reload`

   `$ systemctl restart docker`

* how to solve docker container "apt-get update" failure issue

  If users can't execute sudo apt-get update successfully in docker container, it might because of DNS issue. Users can follow up below steps to have a try:

    first, check the primary and secondary DNS server addresses:

    `$ nmcli dev show | grep 'IP4.DNS'`

    > IP4.DNS[1]: 10.0.0.2

    > IP4.DNS[2]: 10.0.0.3


    second, create a file /etc/docker/daemon.json:

    `$ sudo vi /etc/docker/daemon.json`
    
    third, put following content in /etc/docker/daemon.json:

    > {
    >  "dns": ["10.0.0.2", "10.0.0.3"]
    > }

    finally, restart docker:

    `$ sudo service docker restart`

