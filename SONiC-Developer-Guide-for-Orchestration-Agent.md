# SONiC Developer Guide for Orchestration Agent

## Writing your orchagent
There are a few git repos that you will likely touch or read when writing or editing an agent:

[Switch State Service] (https://github.com/Azure/sonic-swss) (contains all the agents and redis schema and is where the majority of your code will be)

[SONiC SAI Redis] (https://github.com/Azure/sonic-sairedis) (c++ library for interfacing to SAI objects in Redis)

[Switch State Service Common Library] (https://github.com/Azure/sonic-swss-common) (contains the libraries used by swss)

[SAI] (https://github.com/opencomputeproject/SAI) (Switch Abstraction Interface)

Make sure to copy the libraries into your test switch and into the respective docker contains if you modify them. sairedis goes into orchagent and syncd. sonic-swss goes into orchagent. sonic-swss-common goes into orchagent.

### doTask
doTask is used to read from the APP_DB. The method should be in your orchagent code and use switch/if statements to parse the redis database entries. Depending on the action you want to take when you read a certain attribute, you can write additional methods that are called within doTask. Take a look at existing orchagents for sample code. **If you're writing a new orchagent, make sure that you write a redis schema as well in [sonic-swss] (https://github.com/Azure/sonic-swss/blob/master/doc/swss-schema.md)**.

### SAI Attributes
Use the respective [SAI header] (https://github.com/opencomputeproject/SAI/tree/master/inc) files to check to see what SAI attributes you need for your orchagent. 

## Testing your orchagent
Copy your orchagent binary over to the orchagent docker container using `docker cp orchagent orchagent:/`

Run `docker exec -it syncd bash` which will run bash in the syncd docker container

**Make sure to run `docker exec -it database bash` and then `redis-cli` and `flushall` the database BEFORE running syncd**

### syncd For Broadcom Switches
In the syncd container, run `syncd` which will run syncd

### syncd For Mellanox Switches
In the syncd container, run `service syncd start` which will run syncd

### Running Orchagent
Run `docker exec -it orchagent bash` outside the docker container

Run `./orchagent` to run the orchagent (you may have to use `chmod u+x orchagent` to grant permissions to run the binary)

You may have to use the swssconfig command to insert your .json into APP_DB in the orchagent docker container (command: "swssconfig name_of_json.json" [Examples] (https://github.com/Azure/sonic-swss/tree/master/swssconfig/sample)).

### portsyncd for S6000 Switches
Run `portsyncd -f ./etc/ssw/ACS-S6000/port_config.ini &` to configure the ports on the switch (might be optional)

### portsyncd for MSN2700 Switches
Run `portsyncd -f ./etc/ssw/ACS-MSN2700/port_config.ini &`  to configure the ports on the switch (might be optional)

Run `intfsyncd &` to bring up the interfaces

Run `neighsyncd &` to bring up the neighbor listener

## Logging and Debugging
You can look at the switch syslog (/var/logs/syslog)

If at any point syncd or orchagent stops logging, run `service rsyslog restart` in the docker container to restart the log service.






