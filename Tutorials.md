#Tutorials

Many of the tutorials on the websites are either A) confusing, or B) too in-depth. Read below to see what we thought we could do better on.


##Sumo

###Basic Sumo run-through

This tutorial is the Hello Sumo tutorial found [here](http://sumo.dlr.de/wiki/Tutorials/Hello_Sumo). This will show you how to create your own simulation from nothing.

1. Create a directory to place your files in. In my case, I called this Hello-Sumo/.

2. The two necessary components to run a simulation are: a road network(described in the .net.xml) and cars to run on the network(described by the .rou.xml file). The first of these is generated from two parts. The first is a list of nodes, or junctions in the road network(a .nod.xml file). The second is a list of edges, which describes how those junctions are connected(a .edg.xml file). Note: these two files are only used to generate the .net.xml file. First create a file called hello.nod.xml, and in it describe three nodes like this:

'
    <nodes>
        <node id="1" x="-250.0" y="0.0" />
        <node id="2" x="+250.0" y="0.0" />
        <node id="3" x="+251.0" y="0.0" />
    </nodes>
'