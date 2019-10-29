dhcp01 down
create static IPs : web - 10.0.5.4 ad - 10.0.5.6 wks - 10.0.5.3 fs -1 10.0.5.8 dns - 10.0.5.6

To replace the dhcp server I will install a dhcp server and dhcp server tools through ad onto fs using server manager.
I also configured the firewall to add http and https as defined services I did this  by adding ports 80 443 to listenting "/etc/sites/available/https.conf".






