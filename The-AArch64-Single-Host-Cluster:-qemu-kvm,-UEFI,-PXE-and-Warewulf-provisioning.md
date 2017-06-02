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

## Create (and run) master VM and install CentOS in it

Note: Make sure that _default_ network is active, if not activate it:
```
# virsh net-list --all
 Name                 State      Autostart     Persistent
----------------------------------------------------------
 default              inactive   no            yes
 
# virsh net-start default
Network default started
 
# virsh net-list --all
 Name                 State      Autostart     Persistent
----------------------------------------------------------
 default              active     no            yes
 
#
```

Let's create VM with 2048MB RAM and 2 CPUs. Let's name it _centos-master_:
```
# virt-install --connect qemu:///system --name centos-master --memory 2048 --vcpus 2 --location /var/lib/libvirt/images/CentOS-7-aarch64-Everything.iso --disk /var/lib/libvirt/images/centos-master.img --graphics none --boot uefi
 
Starting install...
Retrieving file .treeinfo...                                                                                                                                                                                                                                                            |  606 B  00:00:00    
Retrieving file vmlinuz...                                                                                                                                                                                                                                                              |  10 MB  00:00:00    
Retrieving file initrd.img...                                                                                                                                                                                                                                                           |  63 MB  00:00:00    
Creating domain...                                                                                                                                                                                                                                                                      |    0 B  00:00:01    
Connected to domain centos-master
Escape character is ^]
add-symbol-file /home/jenkins/workspace/edk2/rpmbuild/rpm/BUILD/edk2.git/Build/ArmVirtQemu-AARCH64/DEBUG_GCC49/AARCH64/ArmPlatformPkg/PrePeiCore/PrePeiCoreUniCore/DEBUG/ArmPlatformPrePeiCore.dll 0x1800
add-symbol-file /home/jenkins/workspace/edk2/rpmbuild/rpm/BUILD/edk2.git/Build/ArmVirtQemu-AARCH64/DEBUG_GCC49/AARCH64/MdeModulePkg/Core/Pei/PeiMain/DEBUG/PeiCore.dll 0xC180
Register PPI Notify: DCD0BE23-9586-40F4-B643-06522CED4EDE
Install PPI: 8C8CE578-8A3D-4F1C-9935-896185C32DD3
Install PPI: 5473C07A-3DCB-4DCA-BD6F-1E9689E7349A
The 0th FV start address is 0x00000001000, size is 0x001FF000, handle is 0x1000
Register PPI Notify: 49EDB1C1-BF21-4761-BB12-EB0031AABB39
Register PPI Notify: EA7CA24B-DED5-4DAD-A389-BF827E8F9B38
Install PPI: B9E0ABFE-5979-4914-977F-6DEE78C278A6
Install PPI: DBE23AA9-A345-4B97-85B6-B226F1617389
add-symbol-file /home/jenkins/workspace/edk2/rpmbuild/rpm/BUILD/edk2.git/Build/ArmVirtQemu-AARCH64/DEBUG_GCC49/AARCH64/MdeModulePkg/Universal/PCD/Pei/Pcd/DEBUG/PcdPeim.dll 0x3D800
Loading PEIM at 0x0000003D720 EntryPoint=0x0000003D800 PcdPeim.efi
Install PPI: 06E81C58-4AD7-44BC-8390-F10265F72480
Install PPI: 01F34D25-4DE2-23AD-3FF3-36353FF323F1
Install PPI: 4D8B155B-C059-4C8F-8926-06FD4331DB8A
Install PPI: A60C6B59-E459-425D-9C69-0BCC9CB27D81
add-symbol-file /home/jenkins/workspace/edk2/rpmbuild/rpm/BUILD/edk2.git/Build/ArmVirtQemu-AARCH64/DEBUG_GCC49/AARCH64/ArmPlatformPkg/MemoryInitPei/MemoryInitPeim/DEBUG/MemoryInit.dll 0x2DE80
Loading PEIM at 0x0000002DDA0 EntryPoint=0x0000002DE80 MemoryInit.efi
Memory Init PEIM Loaded
ArmPlatformInitializeSystemMemory: System RAM @ 0x40000000 - 0xBFFFFFFF
PeiInstallPeiMemory MemoryBegin 0xBC000000, MemoryLength 0x4000000
ArmPlatformGetVirtualMemoryMap: Dumping System DRAM Memory Map:
        PhysicalBase: 0x40000000
        VirtualBase: 0x40000000
        Length: 0x80000000
Temp Stack : BaseAddress=0x4007E010 Length=0x1FF0
Temp Heap  : BaseAddress=0x4007C020 Length=0x1FF0
Total temporary memory:    16352 bytes.
  temporary memory stack ever used: 8176 bytes.
  temporary memory heap used:       6488 bytes.
Old Stack size 8176, New stack size 131072
Stack Hob: BaseAddress=0xBC000000 Length=0x20000
Heap Offset = 0x7BFA3FE0 Stack Offset = 0x7BFA0000
add-symbol-file /home/jenkins/workspace/edk2/rpmbuild/rpm/BUILD/edk2.git/Build/ArmVirtQemu-AARCH64/DEBUG_GCC49/AARCH64/MdeModulePkg/Core/Pei/PeiMain/DEBUG/PeiCore.dll 0xBFFE0240
Loading PEIM at 0x000BFFE0160 EntryPoint=0x000BFFE0240 PeiCore.efi
Reinstall PPI: 8C8CE578-8A3D-4F1C-9935-896185C32DD3
Reinstall PPI: 5473C07A-3DCB-4DCA-BD6F-1E9689E7349A
Reinstall PPI: B9E0ABFE-5979-4914-977F-6DEE78C278A6
Install PPI: F894643D-C449-42D1-8EA8-85BDD8C65BDE
add-symbol-file /home/jenkins/workspace/edk2/rpmbuild/rpm/BUILD/edk2.git/Build/ArmVirtQemu-AARCH64/DEBUG_GCC49/AARCH64/ArmPkg/Drivers/CpuPei/CpuPei/DEBUG/CpuPei.dll 0xBFFD9240
Loading PEIM at 0x000BFFD9160 EntryPoint=0x000BFFD9240 CpuPei.efi
add-symbol-file /home/jenkins/workspace/edk2/rpmbuild/rpm/BUILD/edk2.git/Build/ArmVirtQemu-AARCH64/DEBUG_GCC49/AARCH64/ArmPlatformPkg/PlatformPei/PlatformPeim/DEBUG/PlatformPei.dll 0xBFFD2240
Loading PEIM at 0x000BFFD2160 EntryPoint=0x000BFFD2240 PlatformPei.efi
Platform PEIM Loaded
PlatformPeim: PL011 UART @ 0x9000000
Install PPI: 7408D748-FC8C-4EE6-9288-C4BEC092A410
add-symbol-file /home/jenkins/workspace/edk2/rpmbuild/rpm/BUILD/edk2.git/Build/ArmVirtQemu-AARCH64/DEBUG_GCC49/AARCH64/MdeModulePkg/Core/DxeIplPeim/DxeIpl/DEBUG/DxeIpl.dll 0xBFFB0240
Loading PEIM at 0x000BFFB0160 EntryPoint=0x000BFFB0240 DxeIpl.efi
Install PPI: EE4E5898-3914-4259-9D6E-DC7BD79403CF
Install PPI: 1A36E4E7-FAB6-476A-8E75-695A0576FDD7
Install PPI: 0AE8CE5D-E448-4437-A8D7-EBF5F194F731
Customized Guided section Memory Size required is 0x82BD90 and address is 0xBF773000
Allocated Memory unaligned: Address = 0xBEF47000, Pages = 0x82C, Type = 4
After aligning to 0x10 bytes: Address = 0xBEF47000, Pages = 0x82C
Updated aligned-mem HOB with BaseAddress = BEF47000, Length = 82C000, MemoryType = 4
Install PPI: EA7CA24B-DED5-4DAD-A389-BF827E8F9B38
.
.
.
```

Note: As you can notice above, VM has started just after it's been created. You can press _Ctrl+]_ (a.k.a _^]_) at any time in order to return to your _host machine_ shell. Then you can return back to the guest VM by typing:
```
# virsh console centos-master
Connected to domain centos-master
Escape character is ^]
.
.
.
```
During **CentOS** installation process (using text interface), you can enter 'r' command to refresh current screen which may not be immediately visible after returning to VM console.

The text interface of **CentOS** installed should finally appear:
```
================================================================================
Installation
 
 1) [x] Language settings                 2) [!] Time settings
        (English (United States))                (Timezone is not set.)
 3) [x] Installation source               4) [!] Software selection
        (Local media)                            (Minimal Install)
 5) [!] Installation Destination          6) [x] Kdump
        (No disks selected)                      (Kdump is enabled)
 7) [ ] Network configuration             8) [!] Root password
        (Not connected)                          (Password is not set.)
 9) [!] User creation
        (No user will be created)
  Please make your choice from above ['q' to quit | 'b' to begin installation |
  'r' to refresh]:
```
