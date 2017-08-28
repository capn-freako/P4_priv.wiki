# Welcome to the P4 wiki!

**Current release: _v0.6_**

The GitHub repository associated with this wiki contains code for modeling P4-programmable switches, at the architectural level. Currently, the only thing here is a purely behavioral P4 interpreter. This interpreter can be used to test abstract P4 scripts, by watching what happens to data packets moving through the model.

## Quick start instructions:

1. If you haven't already, install [Stack](https://haskell-lang.org/get-started).
2. Fork/clone this repository.
3. From within the top level of the resultant folder, execute:  
    `stack test`
4. To add your own tests, add to the example code in `test/Examples.hs`, adding additional entries to the list in *main*, to exercise your new code. (Feel free to comment out those you've lost interest in.)

## Example output:

````
Davids-Air-2:P4 dbanas$ stack test
{snip}
Testing dummy...
	Hello, World!
Testing simple...
Output packets (2):
Packet:
	In port:		1
	Out port:		0
	VLAN ID:		0
	Dropped:		False
	Source MAC Addr:	82
	Destination MAC Addr:	83
	Ethernet type:		IP
	Payload size:		10

Packet:
	In port:		2
	Out port:		1
	VLAN ID:		0
	Dropped:		True
	Source MAC Addr:	83
	Destination MAC Addr:	82
	Ethernet type:		NMB
	Payload size:		10

Final switch state:
Packets lost:		0
Packets dropped:	1
Packets matched:	1
Table hits:		fromList [(0,1)]
Port MAC addresses:	fromList [(1,82),(2,83)]

Testing test...
Final switch state: PASS
Packet comparison results: All match.
Testing test1...
Final switch state: PASS
Packet comparison results: All match.
````

## For developers only

To generate the documentation for the source code, to help you fix/improve it, from the top-level directory:  
`stack haddock`

**Warning: This may take quite a while, if you've never generated the documentation for the standard libraries.**

You'll find the resultant HTML documentation root at:  
`.stackwork/install/<platform>/<resolver>/<GHC ver.>/doc/index.html`
