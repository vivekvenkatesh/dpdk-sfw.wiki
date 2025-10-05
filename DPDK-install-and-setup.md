
# Setup

First step to get started on the simple stateful firewall (SFW) application that we are building is to setup DPDK on your development machine. For this I am using the following methodology:

My linux laptop has the following spec:

* 40 GB RAM
* 500 GB harddisk
* 4 physical cores and 8 logical cores with hyperthreading
* Running pop-os (debian based distro)

Since I use this laptop as a daily driver, rather than messing up with it, I have decided to create a VM using **virt-manger** for installing and setting up DPDK for developing this SFW application. 

## Creating the VM to run dpdk

### Install necessary packages

For creating and managing the VM, we will use the virt-manager application. 

```
sudo apt-get install virt-manager
sudo apt install qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils
sudo systemctl start libvirtd
sudo systemctl start libvirtd
sudo adduser $USER libvirt
sudo adduser $USER kvm
```

Check the status of the libvirtd by running the below command:

```
sudo systemctl status libvirtd
```

### Create bridge network

* Create a bridge network for communicating between host OS (laptop) and guest OS (VM) 

* DPDK application that we will be building will bind one or more interfaces inside the VM for sending or receiving pkts and execute the stateful firewall logic.
 
* By default when you create the VM, there will be a 'default bridge network with NAT' available. This will allow the VM to communicate with the internet through your host's management interface (Ethernet or WiFi adapter) with NATTing done. In addition to this management network, we can create an additional private bridge network (no NAT) for testing our SFW dpdk application. In this bridge network, only our host OS will be able to talk to guest OS.  

To create the test bridge network, create a file name 'br-net1.xml'

```
<network>
  <name>br-net1</name>
  <bridge name='priv-br1'/>
  <ip address='192.168.100.1' netmask='255.255.255.0'>
  </ip>
</network>
```
Then use the virsh utility:

```
sudo virsh net-define br-net1.xml
sudo virsh net-define br-net1.xml
sudo virsh net-define br-net1.xml
brctl show
```
### Create the VM

Create the VM with the following spec:

```
 +------------------------------------------+
 |                VM                        |
 |------------------------------------------|
 |   ubuntu-24.04.3-live-server-amd64.iso   |
 |   RAM: 8 GB                              |
 |   vCPUs: 4                               |
 |   Hard disk: 30 GB                       |
 |------------------------------------------|
 |    mgmt vNIC1       test vNIC2 and vNIC3 |
 +------------------------------------------+
       |                       |         |
       |                       |         |
       |                       |         |
 +-----|--------------+    +--------------------+
 |  default bridge nw |    | br-net1 bridge nw  |
 +--------------------+    +--------------------+
```
