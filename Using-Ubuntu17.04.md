## Some Ubuntu 17.04 CLI

 * ip link set if down / up
 * ip addr add z.z.z.z/24 dev inf 
 * ip route add default via z.z.z.z
 * route -n
 * show /proc/net/arp
 * list the device: nmcli dev status 

## To enable service networking restart
Just get rid of the two "if...fi" blocks in pre-start and post-stop in /etc/init/networking.conf so that "service networking restart" to work again.
 

