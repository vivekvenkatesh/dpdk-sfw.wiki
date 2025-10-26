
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

Since we are running DPDK inside a VM, the following updates need to be done to the default VM configuration:

```
sudo virsh edit <vm_name>
```

IOMMU may not be enabled on the VM by default. To enable this, first make sure that Intel VT-x an Intel VT-d are enabled from host machine's BIOS. Then run the below command and add the following entries to the xml.

```
  <features>
    ...
    <ioapic driver="qemu"/>
  </features>

  <devices>
    ...
    <iommu model="intel">
      <driver intremap="on" caching_mode="on" aw_bits="48"/>
    </iommu>
  </devices>
```

Initializing PCI device from within the VM might fail if the default model type of virtio is used for the bridge interfaces in the host OS. For me it worked better with vmxnet3.

```

    <interface type="network">
      <mac address="52:54:00:6a:52:76"/>
      <source network="br-net1"/>
      <model type="vmxnet3"/>
      <address type="pci" domain="0x0000" bus="0x01" slot="0x00" function="0x0"/>
    </interface>

    <interface type="network">
      <mac address="52:54:00:20:32:9d"/>
      <source network="br-net1"/>
      <model type="vmxnet3"/>
      <address type="pci" domain="0x0000" bus="0x07" slot="0x00" function="0x0"/>
    </interface>
```

### Setup DPDK inside the VM

#### Install necessary packages

```
sudo apt update
sudo apt install -y build-essential meson ninja-build python3-pyelftools libnuma-dev
```

#### Get latest DPDK source code 

Download from https://core.dpdk.org/download/ and compile the source code:

```
wget https://fast.dpdk.org/rel/dpdk-24.11.3.tar.xz
tar xf dpdk-24.11.3.tar.xz
cd dpdk-stable-24.11.3/
meson build
cd build
ninja
sudo ninja install
sudo ldconfig
```

#### Configure hugepages

Allocate 2048 pages of 2MB each (4 GB RAM)

```
echo 2048 | sudo tee /sys/kernel/mm/hugepages/hugepages-2048kB/nr_hugepages
sudo mkdir -p /dev/hugepages
sudo mount -t hugetlbfs nodev /dev/hugepages
sudo chown -R $USER:$USER /dev/hugepages
```

To make this permanent across reboots:

Add the following to /etc/fstab, where uid and gid of 1000 corresponds to that of the user who is running the dpdk application. This can be found by running `id -u` and `id -g` commands. 

```
nodev /dev/hugepages hugetlbfs mode=1770,uid=1000,gid=1000 0 0
```

Then add the following contents to the field of GRUB_CMDLINE_LINUX_DEFAULT in /etc/default/grub (note: just add to whatever content is already present in your system):

```
GRUB_CMDLINE_LINUX_DEFAULT="default_hugepagesz=2M hugepagesz=2M hugepages=2048"
```

#### Add necessary permissions for DPDK to access VFIO device

Create a file `/etc/udev/rules.d/99-dpdk.rules` and add the below contents:

```
SUBSYSTEM=="vfio", GROUP="dpdk1", MODE="0660"
```

#### Bind the virtual NICs to be used by DPDK

Next step is to bind the interface (or virtual NIC) which will be taken over by DPDK for processing RX traffic and sending TX traffic. To do this, first load the vfio-pci kernel module:

```
sudo modprobe vfio-pci
```

Initially the interfaces are managed by the Linux Kernel. In my setup, enp8s0 is used for management traffic and enp1s0 & enp7s0 is available for testing purpose. 

```
dpdk1@dpdk1:~/softwares/dpdk/dpdk-stable-24.11.3/usertools$ ./dpdk-devbind.py --status

Network devices using kernel driver
===================================
0000:01:00.0 'Virtio 1.0 network device 1041' if=enp1s0 drv=virtio-pci unused=vfio-pci *Active*
0000:07:00.0 'Virtio 1.0 network device 1041' if=enp7s0 drv=virtio-pci unused=vfio-pci *Active*
0000:08:00.0 'Virtio 1.0 network device 1041' if=enp8s0 drv=virtio-pci unused=vfio-pci *Active*

No 'Baseband' devices detected
==============================

No 'Crypto' devices detected
============================

No 'DMA' devices detected
=========================

No 'Eventdev' devices detected
==============================

No 'Mempool' devices detected
=============================

No 'Compress' devices detected
==============================

Misc (rawdev) devices using kernel driver
=========================================
0000:04:00.0 'Virtio 1.0 block device 1042' drv=virtio-pci unused=vfio-pci 

No 'Regex' devices detected
===========================

No 'ML' devices detected
========================
```

To bind interface enp1s0 to DPDK,

```
dpdk1@dpdk1:~/softwares/dpdk/dpdk-stable-24.11.3/usertools$ sudo ./dpdk-devbind.py --bind=vfio-pci 0000:01:00.0
dpdk1@dpdk1:~/softwares/dpdk/dpdk-stable-24.11.3/usertools$ ./dpdk-devbind.py --status

Network devices using DPDK-compatible driver
============================================
0000:01:00.0 'Virtio 1.0 network device 1041' drv=vfio-pci unused=

Network devices using kernel driver
===================================
0000:07:00.0 'Virtio 1.0 network device 1041' if=enp7s0 drv=virtio-pci unused=vfio-pci *Active*
0000:08:00.0 'Virtio 1.0 network device 1041' if=enp8s0 drv=virtio-pci unused=vfio-pci *Active*

No 'Baseband' devices detected
==============================

No 'Crypto' devices detected
============================

No 'DMA' devices detected
=========================

No 'Eventdev' devices detected
==============================

No 'Mempool' devices detected
=============================

No 'Compress' devices detected
==============================

Misc (rawdev) devices using kernel driver
=========================================
0000:04:00.0 'Virtio 1.0 block device 1042' drv=virtio-pci unused=vfio-pci 

No 'Regex' devices detected
===========================

No 'ML' devices detected
========================
```

Note:

- In case you have any IP already assigned to the interface, the above operation will fail. In such a case, bring down the interface before binding it to DPDK:

```
sudo ip link set enp1s0 down
```

Now the binding will go through fine. 

### Setup TAP interface inside the VM

Since the goal of this application is to allow only response to outbound connection but reject inbound connections, for simplicity, to avoid writing custom application logic in DPDK to generate the TCP / ICMP packets, make use of the linux OS's TCP/IP stack for this purpose. 

This is how it works. First create a TAP interface:

Create the file `/etc/systemd/system/tap0.service`

```
[Unit]
Description=Create TAP interface tap0
DefaultDependencies=no
Before=network-pre.target
Wants=network-pre.target

[Service]
Type=oneshot
ExecStart=/sbin/ip tuntap add dev tap0 mode tap user dpdk1
ExecStartPost=/sbin/ip link set tap0 up
ExecStop=/sbin/ip link set tap0 down
ExecStopPost=/sbin/ip tuntap del dev tap0 mode tap
RemainAfterExit=yes

[Install]
WantedBy=multi-user.target
```

Then enable the TAP interface by running the following commands:

```
sudo systemctl daemon-reload
sudo systemctl start tap0.service
```