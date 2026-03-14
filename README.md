# tp4-communication-vlan-avec-routeur
faire communiquer 2 vlan

jai un switch un routeur et 2 pc

pc rh
ip 192.168.10.10
mask 255.255.255.0
gateway 192.168.10.1

pc it
ip 192.168.20.10
mask 255.255.255.0
gateway 192.168.20.1

sur le switch

port fa0 1 vlan 10
port fa0 2 vlan 20

port fa0 24 trunk vers routeur

sur le routeur

interface g0 0 10
ip 192.168.10.1

interface g0 0 20
ip 192.168.20.1

test ping 192.168.10.10

ca marche
le routeur fait passer les vlan

tp fait sur packet tracer
