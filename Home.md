USN-2GI17CS074
COMMAND:-ip
options:-4,6,B,D,I;
ip-show,manipulate routing,devices,policy routing and tunnels.
 
OPTIONS:'4'
With -4 option we can print information relating to IPV4 only
IPV4:- IPV4 stands for internet protocol version 4.it is the underlying technology that makes it 
possible for us to connect our devices to the web.whenever a device access a internet it is assigned a unique 
numerical ip address.
example:-you can disable ip address on all the ppp(point to point)interfaces:
ip -4 addr flush label "ppp*"

here is an another example for all the ethernet interfaces
ip -4 addr flush label "eth*"
### only show  TCP/IP IPV4 ##
ip -4 a

'6':-similarly with this options you can print information related to IPV6 only
IPV6:-IPV6 is the 6th version to the protocol and succesor to IPV4. the main difference is that 
it utilizes 128 bit addresses.IPV4 uses 32 bit for internet addresses.
### only show TCP/IP IPV6
ip -6 a

'B':-shortcut for family bridge.
'D':-shortcut for family decnet.
'I':-shortcut for family ipx.

