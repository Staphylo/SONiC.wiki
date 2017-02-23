# SAI version used in SONiC-V2
* https://github.com/opencomputeproject/SAI/tree/v0.9.4

# Prepare for Build
* Clone [sonic-build-tools](https://github.com/Azure/sonic-build-tools) repo from GitHub
```
$ git clone https://github.com/Azure/sonic-build-tools
```

* Clone [sonic-buildimage](https://github.com/Azure/sonic-buildimage) repo from GitHub
```
$ git clone https://github.com/Azure/sonic-buildimage
$ git submodule init
$ git submodule update --recursive
```

* Copy vendor specific packages into `sonic-buildimage/src/<vendor>-sdk/` directory. List of all required packages can be found in `sonic-buildimage/src/<vendor>-sdk/filelist.txt`

# Compiling Image

**local/sonic-slave** image is required in order to build SONIC image. Build of SONIC image should be started from **local/sonic-slave** container.

* Use existing **local/sonic-slave** docker image if available:
```
$ docker images | grep `“`local/sonic-slave`”` | grep latest
$ local/sonic-slave                             latest              0af3dda62d2f        25 hours ago        3.002 GB
```

* Build docker image if image does not exist
```
$ cd sonic-build-tools/
$ ./build.sh sonic-slave
$ docker images | grep `“`local/sonic-slave`”` | grep latest
$ local/sonic-slave                             latest              0af3dda62d2f        25 hours ago        3.002 GB
```

* Run **local/sonic-slave** container with **--privileged** option:
```
$ cd sonic-buildimage/
$ docker run --privileged -v $PWD:/sonic -it local/sonic-slave
```

* Run make to build image. User name and password should be **admin**. This is required for deploy stage:
```
$ cd /sonic
$ make <vendor>-all USERNAME=`“`admin`”` PASSWORD_ENCRYPTED="$(perl -e 'print crypt(`“`admin`”`, `“`salt`”`),"\n"')"
```