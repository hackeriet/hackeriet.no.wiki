----
14¤h1. IP Plan

h2. network list

h4. vlan2 | 10.10.2.1/24 | no ipv6 | kontor | star |

h4. vlan3 | 10.10.3.1/24 |2a02:ed06:3::1/64 | wired,hackeriet | routed at star

| 10.10.3.10 | no ipv6 | johan.hackeriet.no | canon printer |
| 10.10.3.11 | no ipv6 | ottman.hackeriet.no | xerox phaser printer |
| 10.10.3.20 | no ipv6 | dc\-ap1 | access point, possibly physically on vlan130. hackeriet / hackeriet mgmt pw. |
| 10.10.3.21 | 2001:16d8:eee2:3::21 | razor.hackeriet.no | (SDR station) |
| on dhcpv4 | autoconf ipv6 (in DNS) | vending.hackeriet.no | |
| on dhcpv4 | autoconf ipv6 (in DNS) | humladoor.hackeriet.no | |

h4. vlan10 | 10.10.10.1/24 | 2a02:ed06:10::1/64 | hausmania | star |

h4. vlan23 | 10.0.23.0/24 | 2a02:ed06:23::1/64 | mgmt | hole\-sw |
| 10.0.23.1 | no | hole\-sw (lo0) | Cisco 3560 | server rack |
| 10.0.23.3 | no | hackeriet\-sw | (Catalyst 2960G) nettlaug@ / hauspw. replaces "hsw6" |
| 10.0.23.5 | no | haus\-core\-sw | (Catalyst 2960G) nettlaug@, hauspw. in the basement. |
| 10.0.23.6 | no | haus\-4etg\-sw | (Procurve 2626 J4900B) manager / hauspw. forth floor by door to room 1405. |
| 10.0.23.8 | ? | haus\-3etg\-sw | third floor by door to room 1309. (not in place yet) |
| 10.0.23.9 | no | haus\-musikk\-sw | (J8164A) hallway outside https://hackeriet.no/hausrom/2102.html , between musikk and hvite brakker. |
| 10.0.23.10 | no | haus\-2etg\-sw | (Procurve 2626 / J4900B) Outside https://hackeriet.no/hausrom/1209.html 2nd floor, outside Mons' room/capoeira room  |
| 10.0.23.11 | no | hack\-tor1\-sw | admin / adminpw. at top of rack one, brocade fcx648 |
| 10.0.23.12 | ? | unconfigured. apc power distribution unit. admin / hackeriet mgmt pw. |
| 10.0.23.13 | ? | hackeriet\-ap1. (tidl. humla1130ap\-1) | admin / hackeriet mgmt pw. |

h4. vlan24 | 10.0.24.0/24 | 2a02:ed06:24::1/64 | mgmt,nettlaug | hole\-sw |

h4. vlan25 | 10.0.25.0/24 | 2a02:ed06:25::1/64 | wlan,public,haus | hole\-sw |

h4. vlan130 | 185.35.202.192/26 | 2a02:ed06::/64 | srv,hackeriet | hole\-sw |

| 185.35.202.196 | 2a02:ed06::196 | plague.hackeriet.no (lafa) |
| 185.35.202.198 | 2a02:ed06::198 | wasp.hackeriet.no (lasse) |
| 185.35.202.200 | 2a02:ed06::200 | tepewqukumatz.hackeriet.no (huayra) |
| 185.35.202.201 | 2a02:ed06::201 | bane.hackeriet.no (atluxity) |
| 185.35.202.202 | 2a02:ed06::202 | blade.hackeriet.no |
| 185.35.202.203 | 2a02:ed06::203 | tone.hackeriet.no (capitol) |
| 185.35.202.204 | 2a02:ed06::204 | tone2.hackeriet.no (capitol) |
| 185.35.202.205 | 2a02:ed06::205 | cereal.hackeriet.no (comotion) |
| 185.35.202.206 | 2a02:ed06::206 | ntp1.hackeriet.no (lasse) |
| 185.35.202.207 | 2a02:ed06::207 | ns1.hackeriet.no (sjn) |
| 185.35.202.208 | 2a02:ed06::208 | foo.hackeriet.no (sjn) |
| 185.35.202.209 | 2a02:ed06::209 | henrik.hackeriet.no (capitol) |
| 185.35.202.222 | 2a02:ed06::222 | tor\-exit\-readme.hackeriet.no (comotion) |
| 185.35.202.240/28 | | exterior NAT and VPN network \- less the dhcp below |
| 185.35.202.252 \- 185.35.202.254 | | dhcp\-range, only for installation. |

h2. Configuration examples

For /etc/network/interfaces:
<pre>
iface eth0 inet static
  address 185.35.202.XXX
  netmask 255.255.255.192
  gateway 185.35.202.193
  dns\-nameserver 91.205.184.10 91.205.187.202

iface eth0 inet6 static
        address 2a02:ed06::XXX
        netmask 64
        gateway 2a02:ed06::1

</pre>



Fiber connection dump:
<pre>
Nett: 185.35.202.192/26
Linknett: 185.35.202.72/30 .73 Blix .74 Hackeriet
Linknett: 2a02:20c8:3460::/126 ::1 Blix ::2 Hackeriet
Nett: 2a02:ed06::/32

nameserver 91.205.184.10
nameserver 91.205.187.202
</pre>

h2. Linknett

2a02:ed06:1000::/48 \- link networks, use ::1/126 and ::2/126.  vlan2100 | 10.0.127.4/30 | no ipv6 | link,star,hole\-sw | \- |

