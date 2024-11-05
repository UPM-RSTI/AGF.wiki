Specific configuration for **Open5gs **5G network core

**Configure the AMF (amf.yaml) with the PLMN required. Additionally, it is important to change the IP address indicating the location of the NF, as well as adapt the sd to the one used in the connector.**

```
  sd: 010203
```

```
ngap:
  - addr: 192.168.61.4
```

```
  mcc: 001
  mnc: 01
```

**Configure the UPF (upf.yaml), indicating the IP address of the NF and the subnet of the N6.**

```
gtpu:
  - addr: 192.168.61.4
```

```
subnet:
  - addr: 10.46.0.1/16
```

**Register the subscriber information through the WebUI.**

```
IMSI: 001010000000001
Subscriber Key (K): 465B5CE8 B199B49F AA5F0A2E E238A6BC
Operator Key (OPc): E8ED289D EBA952E4 283B54E8 8E6183CA
```

**Activate the IPv4 and IPv6 forwarding and add the NAT rule.**

```
sudo sysctl -w net.ipv4.ip_forward=1
sudo sysctl -w net.ipv6.conf.all.forwarding=1
sudo iptables -t nat -A POSTROUTING -s 10.46.0.0/16 ! -o ogstun -j MASQUERADE
sudo ip6tables -t nat -A POSTROUTING -s 2001:db8:cafe::/48 ! -o ogstun -j MASQUERADE
```

**Create the TUN.**

```
sudo ip tuntap add name ogstun mode tun 
sudo ip addr add 10.46.0.1/16 dev ogstun 
sudo ip addr add 2001:db8:cafe::1/48 dev ogstun 
sudo ip link set ogstun up