The aim of this exercise is to create a cluster of qemu-kvm Virtual Machines on a single AArch64 host.

Note: In order to complete this exercise, you need to have administrator privileges (sudo) on the ___host machine___.

As a reference, ******CentOS 7.3****** will be installed in the guest VMs.

Following guest VMs will be created:
* one master machine with DHCP and TFTP server installed and two network interfaces defined so it could act as a gateway for slave VMs,
* several slave machines connected to a shared bridge.

## Define shared bridge (br1)

Use your favorite way to create shared bridge interface, e.g.:
```
# ip link add name br1 type bridge
# ip link set br1 up
# brctl setfd br1 0
# ip link show
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast master br0 state UP mode DEFAULT group default qlen 1000
    link/ether e0:ff:f7:00:20:28 brd ff:ff:ff:ff:ff:ff
3: br1: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UNKNOWN mode DEFAULT group default qlen 1000
#
```

## Install latest UEFI firmware for Qemu

Go to Gerd Hoffmann's page and look for the latest build of edk.git-aarch64 package: https://www.kraxel.org/repos/jenkins/edk2 - install it using rpm command, e.g.:
```
# rpm -ivh https://www.kraxel.org/repos/jenkins/edk2/edk2.git-aarch64-0-20170213.b2458.g5b97eb4.noarch.rpm
Retrieving https://www.kraxel.org/repos/jenkins/edk2/edk2.git-aarch64-0-20170213.b2458.g5b97eb4.noarch.rpm
Preparing...                          ################################# [100%]
Updating / installing...
   1:edk2.git-aarch64-0-20170213.b2458################################# [100%]
# rpm -ql edk2.git-aarch64
/usr/share/doc/edk2.git-aarch64
/usr/share/doc/edk2.git-aarch64/License.txt
/usr/share/edk2.git
/usr/share/edk2.git/aarch64
/usr/share/edk2.git/aarch64/QEMU_EFI-pflash.raw
/usr/share/edk2.git/aarch64/QEMU_EFI.fd
/usr/share/edk2.git/aarch64/QEMU_VARS.fd
/usr/share/edk2.git/aarch64/vars-template-pflash.raw
#
```

## Download latest Centos7.x .iso image

```
# wget http://mirror.centos.org/altarch/7/isos/aarch64/CentOS-7-aarch64-Everything.iso
--2017-02-15 12:51:33--  http://mirror.centos.org/altarch/7/isos/aarch64/CentOS-7-aarch64-Everything.iso
Resolving mirror.centos.org (mirror.centos.org)... 67.212.81.83, 2605:9000:401:103::2
Connecting to mirror.centos.org (mirror.centos.org)|67.212.81.83|:80... connected.
HTTP request sent, awaiting response... 200 OK
Length: 6990577664 (6.5G) [application/octet-stream]
Saving to: 'CentOS-7-aarch64-Everything.iso'
# ls -la CentOS-7-aarch64-Everything.iso
-rw-rw-r--. 1 root root 6990577664 Dec 22 20:17 CentOS-7-aarch64-Everything.iso
# mv CentOS-7-aarch64-Everything.iso /var/lib/libvirt/images
#
```

## Create an empty 20GB disk image

```
# qemu-img create -f qcow2 /var/lib/libvirt/images/centos-master.img 21728526396
Formatting '/var/lib/libvirt/images/centos-master.img', fmt=qcow2 size=21728526396 encryption=off cluster_size=65536 lazy_refcounts=off refcount_bits=16
# chown qemu:qemu /var/lib/libvirt/images/centos-master.img
# ls -la /var/lib/libvirt/images/centos-master.img
-rw-r--r--. 1 qemu qemu 197120 Feb 15 13:42 /var/lib/libvirt/images/centos-master.img
#
```
