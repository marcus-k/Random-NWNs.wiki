The NetworkX graph, node, and edge attributes are listed below.

# Graph
`wire_length`: Length of each nanowire. (&#956;m)

`length`: x-length of the nanowire network. (&#956;m)

`width`: y-length of the nanowire network. (&#956;m)

`size`: Size of the network, `length * width`. (&#956;m&#178;)

`wire_density`: Wire density of the network. (&#956;m&#8315;&#178;)

`wire_num`: Number of wires in the network.

`junction_conductance`: Conductance of the junctions. (S)

`junction_capacitance`: Capacitance of the junctions. (&#956;F)

`wire_diameter`: Diameter of each nanowire. (nm&#178;)

`wire_resistivity`: Resistivity of each nanowire. (n&#937;m)

`break_voltage`: Voltage at which the junction capacitance is overloaded and starts to act like a resistor. (V)

`electrode_list`: List of electrode nodes.

`lines`: List of the Shapely LineStrings uses to represent the nanowires.

`type`: Type of nanowire network representation. (JDA or MNR)

# Nodes
`electrode`: Whether or not this node is an electrode.

`loc`: (MNR only) Location of the junction as a Shapely Point.

In the MNR model, electrodes are *not* split up into multiple nodes. Thus, there can be
junction resistances when a nanowire is connected to an electrode, but there is no inner-wire
resistance for electrodes.

# Edges
`conductance`: Maximum conductance of the nanowire junction.

`is_shorted`: Value of the conductance. If the edge type is `inner`, this will 
be the same as edge `conductance`. If the edge type is `junction`, this will zero
if the voltage across the junction does not surpass the break voltage of the network.
Else, this value is zero.

`capacitance`: Maximum capacitance of the nanowire junction. This is zero if the
edge type is `inner`.

`type`: Type of edge, either `inner` or `junction`.

