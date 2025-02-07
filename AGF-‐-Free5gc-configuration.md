Welcome to the AGF wiki!


Specific configuration for **free5gc **5G network core

# 1. Configure Free5GC

** Configure the docker.compose.yaml with the parameters needed to reach connection with the AGF**
**In the "free5gc-upf" declaration, the port for the GTP tunnel should be added:

```
  ports :
  - " 2152:2152/ udp "
  - " 2152:2152/ tcp "
```
**In the "free-5gc-amf" section, the port for the SCTP connection should be added:**
```
  ports :
  - "48412:38412/sctp"
```

**In the "free5gc-nrf" section, add the dependency on the upf:**
```
  depends_on:
    - db
    - free5gc-upf
```
**Configure if needed the config/upfcfg.yaml to match the CIDR of the DNN with the subnet of the UE. In the example the IP asssigned yo the UE is 60.60.0.1**
```
  dnnList:
    - dnn: internet 
      cidr: 60.60.0.0/16
```
**Add the AGF IP (192.168.43.1 in the example) in the "smfcfg.yaml" in the gNB1 section**
```
  gNB1 : # the name of the node
    type : AN # the type of the node ( AN or UPF )
    an_ip : 192.168.43.1
```
**Modify the CIDR to match the configuration in the "upfcfg.yaml". Bear in mind that modification is only needed on the S-NSSAI that is being used. By default the sd used is "010203"**
```
  dnnUpfInfoList: # DNN information list for this S-NSSAI
    - dnn: internet
      pools:
        - cidr: 60.60.0.0/16
      staticPools:
        - cidr: 60.60.0.0/24
```
**Register the subscriber information through the WebUI. In a web browser, access the VM of the Free5gc in the web dashboard (http://:5000). - user: admin - pass: free5gc. Add a new subscriber without modifyng any parameter. It might be needed to fix the static ipv4 address in the DNN configuration if the CIDR ahs been changed.**

**Add the Network interfaces to the Free5gc VM and the IPtables rules**
**Add the IP needed to the network interface created to connect the Free5gc machine with the STGUTG machine (in the example, enp0s8) It can be donde both with ifconfig or ip .

```
sudo ifconfig enp0s8 192.168.43.3 netmask 255.255.255.0 up
sudo ip addr add 192.168.43.3/24 dev enp0s8
```
**Note both this command are assigns the IP address temporaly. To make changes persistent across reboots, it may be needed to add the changes to the netplan file**

**Enable the IPv4 forwarding, disable the default ubuntu firewall and add the NAT rule. Make sure to use the proper interface of the vm with the free5gc to reach internet**
```
sudo sysctl -w net.ipv4.ip_forward=1
sudo iptables -t nat -A POSTROUTING -o <Interface that reaches internet> -j MASQUERADE
sudo systemctl stop ufw
sudo iptables -I FORWARD 1 -j ACCEPT
```
**This commands are also temporary. It might be useful to wrap them into a shell script that runs at the boot of the machine**

# 2.Configure AGF

**Add the IPs of the scenario to the network interfaces (previously created to interconnect both machines). In the example the addresses are:**

```
sudo ifconfig enp0s9 192.168.43.1 netmask 255.255.255.0 up
sudo ip addr add 192.168.43.1/24 dev enp0s9
```
```
sudo ifconfig enp0s9 60.60.0.3 netmask 255.255.255.0 up
sudo ip addr add 60.60.0.3/24 dev enp0s8
```

**Again note that this commands make changes temporary so it may be needed to fix the IPs at the netplan**

**Modify the config.yaml file to match the network configuration (the example IP addresses are already written in the config file, so in this case, IP addresses can be matched with the ones shown in the figure).**

```
# Network Functions
  amf_ngap: 192.168.43.3
  amf_port: 48412 

  upf_port: 2152

  gnb_gtp: 192.168.43.1
  gnbg_port: 2152

  gnb_ngap: 192.168.43.1
  gnbn_port: 9487
```
**Adapt the UE and gNB configuration to match with the subscriber in the free5gc. The parameters in the example are ones given by default by the core**

```
# UE
  initial_imsi: "208930000000001"
  mcc: "208"
  mnc: "93"

# GNB data
  gnb_id: "\x00\x01\x02"
  gnb_bitlength: 24
  gnb_name: "free5gc"

# UE Authentication Data
  k: "8baf473f2f8fd09487cccbd7097c6862"
  opc: "8e27b6af0e692e750f32667a3b14605d"
  op: "8e27b6af0e692e750f32667a3b14605d"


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


