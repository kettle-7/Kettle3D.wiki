# Kettle3D Technical features
This page contains an alphabetical list of all libraries and technical features in Kettle3D.
## Contents
[`block`](https://github.com/Kettle3D/Kettle3D/wiki/technical#block)  
[`chunk`](https://github.com/Kettle3D/Kettle3D/wiki/technical#chunk)  
[`gherkin`](https://github.com/Kettle3D/Kettle3D/wiki/technical#gherkin)  
[`hostworldsonlan`](https://github.com/Kettle3D/Kettle3D/wiki/technical#hostworldsonlan)  
[`world`](https://github.com/Kettle3D/Kettle3D/wiki/technical#world)

# Block
This library stores all of the blocks in the game. It defines classes such as `Block` (the parent class for all blocks excluding [air](https://github.com/Kettle3D/Kettle3D/wiki/air)), `concrete`, `air` itself, and `glass_wall`. It can be found at [lib/block.py](https://github.com/Kettle3D/Kettle3D/blob/master/lib/block.py).

# Chunk
This library stores the class definitions for `chunk`, which, along with [`gherkin`](https://github.com/Kettle3D/Kettle3D/wiki/technical#gherkin), help save parts of a world. The reason for this is that if you tried to have the whole world as one file, that file would fill your RAM. A chunk contains a 16x16x16 array of blocks. `chunk` contains two classes: `chunk` and `newchunk`, the second of which is used to generate a chunk for the first time. It can be found at [lib/chunk.py](https://github.com/Kettle3D/Kettle3D/blob/master/lib/chunk.py).

# Gherkin
This is a library I created so that I could serialise and de-serialise [`chunk`](https://github.com/Kettle3D/Kettle3D/wiki/technical#chunk) instances. It takes all of the block data and saves it in a dictionary object, then pickles it. On the other end, it unpickles the dictionary object and creates new instances of [`block`](https://github.com/Kettle3D/Kettle3D/wiki/technical#block) with all the block data. It can be found at [lib/gherkin.py](https://github.com/Kettle3D/Kettle3D/blob/master/lib/gherkin.py).

# HostWorldsOnLan
This is a library I'm working on to allow Kettle3D to host a world on LAN. It's still in early development and is not my highest priority at the moment. It can be found at [lib/hostworldsonlan.py](https://github.com/Kettle3D/Kettle3D/blob/master/lib/hostworldsonlan.py).

# World
This library is used to store all the data for a world (player position, world size etc.) so that you can resume from your position next time you use it. It does nt, however, store blocks - that's [`chunk`](https://github.com/Kettle3D/Kettle3D/wiki/technical#chunk)'s job. It can be found at [lib/world.py](https://github.com/Kettle3D/Kettle3D/blob/master/lib/world.py).