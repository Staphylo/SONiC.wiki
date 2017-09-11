[DRAFT - under development]
### Scope
Design document of the port parameters configuration utility in SONiC

### Purpose
Configure port parameters.  
Currently only speed set is covered in this design

### General utility design
- Like many other SONiC CLI utilities implemented in Python.
- Set parameters as a value of an appropriate command line option.  
E.g. '-s' for speed ('-m' for MTU, '-a' for auto negotiation, etc)

#### Usage syntax

		portconfig <portname> [options]
		Optional arguments:  
		  -s <speed> - set port speed. Speed should be specified in megabits or gigabits with units (G)
		  -h         - display this help and exit

#### Usage examples

		portconfig Ethernet0 -s 10000
		portconfig Ethernet4 -s 40G

### Implementation details
Utility parses and validates input arguments. If no error field `speed` in table `PORT_TABLE:<portname>` is updated with the provided value.

#### Arguments parsing
`argparse` module can be used to parse utility input arguments. It is easy to utilize and provides ~automatic~ program help message.  
Initialization example: 

		import argparse
		...
		parser = argparse.ArgumentParser(description='Set SONiC port parameters',
                                     version='1.0.0',
                                     formatter_class=argparse.RawTextHelpFormatter)
		parser.add_argument('-s', '--speed', type='str', help='port speed value', default=None)



#### Connect to SONiC Redis DB
`swsssdk` is the SONiC python module which unifies access to the SONiC Redis DB.  
An example how to set speed 56G ton port Ethernet0:

		import swsssdk
		db = swsssdk.SonicV2Connector(host="127.0.0.1")
		db.connect(db.APPL_DB)
		db.set(db.APPL_DB, "PORT_TABLE:Ethernet0", "speed", "56000")

#### Connection with 'config' shorthand
Utility `config` (`sonic-buildimage/src/sonic-utilities/config/main.py`) needs to be updated in order to provide unified system configuration.  
New command is added under existing group `interface`. New command name is `speed`. It will invoke the `portconfig` utility to set speed.  
Port speed change via `config` utility syntax is:

		config interface speed Etherbet0 100G

## Open questions
- Alternative utility names: sonicport, sonic_portconfig... doesn't really matter as it will be available via `config` anyway.
- input speed validation (need to get list of supported speeds). hard code [10, 25, 50...]? If split?
- if no options specified - error or read and print current settings?

