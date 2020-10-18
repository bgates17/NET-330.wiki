# Setting up OSPF on a network:
## Setting up the routers and computers
* Set each interface with the correct IP's and subnet masks.
* Give the two PC's IP's on their networks.
* I got stuck for a bit because nothing was pinging, but I realized I never turned on the interfaces (A simple but time-consuming mistake haha)
* TURN ON INTERFACES

## Setting up OSPF
* On every router type the following for each interface:
** router ospf 1
** network (network address) (subnet mask) area 0