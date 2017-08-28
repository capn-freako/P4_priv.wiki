# Welcome to the P4 wiki!

**Current release: _v0.7_**

The GitHub repository associated with this wiki contains code for modeling P4-programmable switches, at the architectural level. Currently, there are two models included in this package:

- a purely _behavioral_ P4 interpreter, which can be used to test abstract P4 scripts, by watching what happens to data packets moving through the model, as well as to generate the reference for correct behavior of...
- an _architectural_ model, which is capable of reporting back packet latencies and minimum size requirements of the various buffers in the switch.

## Quick start instructions:

1. If you haven't already, install [Stack](https://haskell-lang.org/get-started).
2. Fork/clone this repository.
3. From within the top level of the resultant folder, execute:  
    `stack test`
4. To add your own tests, add to the example code in either:
    - `test/testInterp.hs`, or
    - `test/testArch.hs`,

   adding additional entries to the list in *main*, to exercise your new code. (Feel free to comment out those you've lost interest in.)

## Example output:

````
Davids-Air-2:P4 dbanas$ stack test
p4-switch-0.1.0.0: unregistering (components added: test:tst-interp)
p4-switch-0.1.0.0: configure (lib + test)
Configuring p4-switch-0.1.0.0...
p4-switch-0.1.0.0: build (lib + test)
Preprocessing library for p4-switch-0.1.0.0..
Building library for p4-switch-0.1.0.0..
[1 of 5] Compiling Language.P4.TH   ( src/Language/P4/TH.hs, .stack-work/dist/x86_64-osx/Cabal-2.0.0.2/build/Language/P4/TH.o )
[2 of 5] Compiling Language.P4.Types ( src/Language/P4/Types.hs, .stack-work/dist/x86_64-osx/Cabal-2.0.0.2/build/Language/P4/Types.o )
[3 of 5] Compiling Language.P4.Util ( src/Language/P4/Util.hs, .stack-work/dist/x86_64-osx/Cabal-2.0.0.2/build/Language/P4/Util.o )
[4 of 5] Compiling Language.P4.Interp ( src/Language/P4/Interp.hs, .stack-work/dist/x86_64-osx/Cabal-2.0.0.2/build/Language/P4/Interp.o )
[5 of 5] Compiling Language.P4.Arch ( src/Language/P4/Arch.hs, .stack-work/dist/x86_64-osx/Cabal-2.0.0.2/build/Language/P4/Arch.o )
Preprocessing test suite 'tst-arch' for p4-switch-0.1.0.0..
Building test suite 'tst-arch' for p4-switch-0.1.0.0..
[1 of 1] Compiling Main             ( test/testArch.hs, .stack-work/dist/x86_64-osx/Cabal-2.0.0.2/build/tst-arch/tst-arch-tmp/Main.o )
Linking .stack-work/dist/x86_64-osx/Cabal-2.0.0.2/build/tst-arch/tst-arch ...
Preprocessing test suite 'tst-interp' for p4-switch-0.1.0.0..
Building test suite 'tst-interp' for p4-switch-0.1.0.0..
[1 of 1] Compiling Main             ( test/testInterp.hs, .stack-work/dist/x86_64-osx/Cabal-2.0.0.2/build/tst-interp/tst-interp-tmp/Main.o )
Linking .stack-work/dist/x86_64-osx/Cabal-2.0.0.2/build/tst-interp/tst-interp ...
p4-switch-0.1.0.0: copy/register
Installing library in /Users/dbanas/Documents/Projects/P4/.stack-work/install/x86_64-osx/nightly-2017-08-17/8.2.1/lib/x86_64-osx-ghc-8.2.1/p4-switch-0.1.0.0-G2j92Q4lqng4BqangR5PNA
Registering library for p4-switch-0.1.0.0..
p4-switch-0.1.0.0: test (suite: tst-arch)
             
Progress: 1/2
Testing simple...
Output packets (2):
Packet:
	In port:		1
	Out port:		2
	VLAN ID:		0
	Dropped:		False
	Input time:		0
	Output time:		3
	Table hits:		[]
	Source MAC Addr:	81
	Destination MAC Addr:	82
	Ethernet type:		IP
	Payload size:		10

Packet:
	In port:		2
	Out port:		1
	VLAN ID:		0
	Dropped:		True
	Input time:		0
	Output time:		4
	Table hits:		[(0,0)]
	Source MAC Addr:	82
	Destination MAC Addr:	81
	Ethernet type:		NMB
	Payload size:		10

Final switch state:
Packets lost:		0
Packets dropped:	1
Packets matched:	1
Table hits:		fromList [(0,1)]
Port MAC addresses:	fromList [(1,81),(2,82),(3,83),(4,84),(5,85),(6,86),(7,87),(8,88),(9,89),(10,90),(11,91),(12,92),(13,93),(14,94),(15,95),(16,96)]
Cycles run:		7
Required memory:
	Ingress buffers:	array (1,16) [(1,1),(2,1),(3,0),(4,0),(5,0),(6,0),(7,0),(8,0),(9,0),(10,0),(11,0),(12,0),(13,0),(14,0),(15,0),(16,0)]
	Egress buffers:		array (1,16) [(1,1),(2,1),(3,0),(4,0),(5,0),(6,0),(7,0),(8,0),(9,0),(10,0),(11,0),(12,0),(13,0),(14,0),(15,0),(16,0)]
	Traffic memory:		1

             
p4-switch-0.1.0.0: test (suite: tst-interp)
             

Testing dummy...
	Hello, World!
Testing simple...
Output packets (2):
Packet:
	In port:		1
	Out port:		0
	VLAN ID:		0
	Dropped:		False
	Input time:		0
	Output time:		0
	Table hits:		[]
	Source MAC Addr:	82
	Destination MAC Addr:	83
	Ethernet type:		IP
	Payload size:		10

Packet:
	In port:		2
	Out port:		1
	VLAN ID:		0
	Dropped:		True
	Input time:		0
	Output time:		0
	Table hits:		[]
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
Testing test2...
Final switch state: PASS
Packet comparison results: All match.
Testing test3...
Final switch state: PASS
Packet comparison results: All match.
Testing test4...
Final switch state: FAIL

Expected:
Packets lost:		1
Packets dropped:	5
Packets matched:	9
Table hits:		fromList [(0,5),(1,4)]
Port MAC addresses:	fromList [(1,81),(2,82),(3,83),(4,84)]

Got:
Packets lost:		0
Packets dropped:	5
Packets matched:	9
Table hits:		fromList [(0,5),(1,4)]
Port MAC addresses:	fromList [(1,81),(2,82),(3,83),(4,84)]


Packet comparison results: All match.

Completed 2 action(s).
````

## For developers only

To generate the documentation for the source code, to help you fix/improve it, from the top-level directory:  
`stack haddock`

**Warning: This may take quite a while, if you've never generated the documentation for the standard libraries.**

You'll find the resultant HTML documentation root at:  
`.stackwork/install/<platform>/<resolver>/<GHC ver.>/doc/index.html`
