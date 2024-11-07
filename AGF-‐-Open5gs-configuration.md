Specific configuration for **Open5gs **5G network core

# 1. Configure Open5gs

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
**Note that this commands are temporary. It might  be useful to wrap them into a shell script that runs at the boot of the machine**

**Create the TUN.**

```
sudo ip tuntap add name ogstun mode tun 
sudo ip addr add 10.46.0.1/16 dev ogstun 
sudo ip addr add 2001:db8:cafe::1/48 dev ogstun 
sudo ip link set ogstun up
```

# 2.Configure AGF

**Add the IPs of the figure to the network interfaces (previously created to interconnect both machines). It can be done both with ifconfig or ip address, if one is not installed. In other example the addresses are:**

```
sudo ifconfig enp0s8 10.45.0.4 netmask 255.255.255.0 up
sudo ip addr add 10.45.0.4/24 dev enp0s8
```
```
sudo ifconfig enp0s9 192.168.61.3 netmask 255.255.255.0 up
sudo ip addr add 192.168.61.3/24 dev enp0s9
```

**Modify the config.yaml file to match the network configuration (the example IP addresses are already written in the config file, so in this case, IP addresses can be matched with the ones shown in the figure).**

```
# Network Functions
  amf_ngap: 192.168.61.4
  amf_port: 38412

  upf_port: 2152

  gnb_gtp: 192.168.61.3
  gnbg_port: 2152

  gnb_ngap: 192.168.61.3
  gnbn_port: 9487
```

**Adapt the UE and gNB configuration to match with the Open5GS ones.**

```
# UE
  initial_imsi: "001010000000001"
  mcc: "001"
  mnc: "01"

# GNB data
  gnb_id: "\x00\x01\x02"
  gnb_bitlength: 24
  gnb_name: "open5gs"

# UE Authentication Data
  k: "465B5CE8B199B49FAA5F0A2EE238A6BC"
  opc: "E8ED289DEBA952E4283B54E88E6183CA"
  op: "E8ED289DEBA952E4283B54E88E6183CA"


  sst: 1
  sd: "010203"
```

**Configure MAC addresses and network interfaces.**

- src_iface is the interface of the STGUTG VM that faces the UE VM (enp0s8 in the example).
- dst_iface is the interface of the STGUTG VM that faces the Open5GS VM on the user plane (enp0s9 in the example).
- ue_number is the number of UEs to be emulated (it depends on the number of VMs deployed as UEs).

```
  # Interaces for traffic
  src_iface: "enp0s8"
  dst_iface: "enp0s9"

  # Number of UEs to use in traffic mode
  ue_number: 1
```

