Staff required for deploy
-------------------------

-   Clone sonic-mgmt repo from github.

`$ git clone `[`https://github.com/Azure/sonic-mgmt`]  
`$ git checkout develop`

Create authentication info
--------------------------

**NOTE:** Should be performed once on SERVER. Username and password
should be **admin**:

`$ mkdir -p /docker/auth`  
`$ docker run --entrypoint htpasswd registry:2 -Bbn admin admin > /docker/auth/htpasswd`

Create certificates
-------------------

**NOTE:** Should be performed once. Server FQDN (common name) should be
SERVER:

`$ mkdir -p /docker/certs`  
`$ openssl req -newkey rsa:4096 -nodes -sha256 -keyout /docker/certs/domain.key -x509 -days 365 -out /docker/certs/domain.crt`

Boot ONIE image
---------------

-   Connect to device with serial console
-   Reboot device
-   In GRUB menu choose ONIE
-   If image with different OS is installed (OpenSwitch, MLNX OS) choose
    ONIE Uninstall OS.
-   Choose ONIE Rescue
-   When boot finished copy SONIC image to device:

`$ scp USER@SERVER:PATH_TO_IMAGE/sonic-generic.bin .`

-   Run install

`$ chmod +x ./sonic-generic.bin`  
`$ ./sonic-generic.bin`

Copy certificate to device
--------------------------

-   Login to device:

`$ ssh admin@DEVICE`

-   Copy certificate:

`$ scp USER@SERVER:/docker/certs/domain.crt .`  
`$ mkdir -p /etc/docker/certs.d/SERVER:5000/`  
`$ sudo cp domain.crt /etc/docker/certs.d/SERVER:5000/ca.crt`

Make docker registry private insecure
-------------------------------------

-   On SERVER and on each device add **DOCKER\_OPTS="${DOCKER\_OPTS}
    --insecure-registry arc-build-server:5000"** option to
    **/etc/default/docker** file.

Run docker registry on SERVER
-----------------------------

-   Verify that docker registry is running on SERVER:

`$ docker ps | grep registry`  
`$ 0ccf0f2f9047        registry:2          "/entrypoint.sh /etc/"   23 hours ago        Up 23 hours         0.0.0.0:5000->5000/tcp   registry`

-   If docker registry container is not running run container:

`$ docker run -d -p 5000:5000 --restart=always --name registry \`  
`-v /docker/auth:/auth -e `“`REGISTRY_AUTH=htpasswd`”` -e `“`REGISTRY_AUTH_HTPASSWD_REALM=Registry`
`Realm`”` \`  
`-e REGISTRY_AUTH_HTPASSWD_PATH=/auth/htpasswd -v /docker/certs:/certs -e REGISTRY_HTTP_TLS_CERTIFICATE=/certs/domain.crt \`  
`-e REGISTRY_HTTP_TLS_KEY=/certs/domain.key registry:2`

-   To restart registry:

`$ docker restart registry`

-   If restart didn't help:

`$ docker stop registry`  
`$ docker rm registry`  
`$ # Run docker registry again`

Push images to docker registry on SERVER
----------------------------------------

-   Login to docker registry:

`$ docker login SERVER:5000`

-   Push each docker image from **sonic-buildimage/target/** directory
    to registry:

`& docker load -i `<image>  
`& docker images | grep docker-database | grep latest`  
`& `<image>`                               latest              `<CONTAINER_ID>`        25 hours ago        223.2 MB`  
`& docker tag -f `<image>`  SERVER:5000/`<image>  
`& docker push SERVER:5000/`<image>

Add device info to Ansible config files
---------------------------------------

-   Add device you want to use to **sonic-mgmt/ansible/inventory** file:

`$ switch`<number>`  ansible_host=SWITCH_NAME  sonic_version=v2  sonic_hwsku=HW`

  [`https://github.com/Azure/sonic-mgmt`]: https://github.com/Azure/sonic-mgmt