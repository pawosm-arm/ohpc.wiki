The aim of this exercise is to create a cluster of qemu-kvm Virtual Machines on a single AArch64 host.

Note: In order to complete this exercise, you need to have administrator privileges (sudo) on the _host machine_.

As a reference, **CentOS 7.3** will be installed in the guest VMs.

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

Go to Gerd Hoffmann's page and look for the latest build of _edk.git-aarch64_ package: https://www.kraxel.org/repos/jenkins/edk2 - install it using rpm command, e.g.:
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
Configure all settings marked with '!' (I usually pick 'Compute Node' for 'Software selection'):
```
================================================================================
Installation
 
 1) [x] Language settings                 2) [x] Time settings
        (English (United States))                (Europe/London timezone)
 3) [x] Installation source               4) [x] Software selection
        (Local media)                            (Compute Node)
 5) [x] Installation Destination          6) [x] Kdump
        (Automatic partitioning                  (Kdump is enabled)
        selected)                         8) [x] Root password
 7) [ ] Network configuration                    (Password is set.)
        (Not connected)
 9) [ ] User creation
        (No user will be created)
  Please make your choice from above ['q' to quit | 'b' to begin installation |
  'r' to refresh]:
```
Enter 'b' command to start installation process:
```
================================================================================
Progress
Setting up the installation environment
.
Creating disklabel on /dev/sda
.
Creating swap on /dev/sda3
.
Creating xfs on /dev/sda4
.
Creating xfs on /dev/sda2
.
Creating efi on /dev/sda1
.
Running pre-installation scripts
.
Starting package installation process
.
.
.
```
Hit _Enter_ when installation process is done in order to reboot the VM:
```
.
.
.
Installing iwl2030-firmware (463/464)
Installing words (464/464)
Performing post-installation setup tasks
Installing boot loader
.
Performing post-installation setup tasks
.
 
Configuring installed system
.
Writing network configuration
.
Creating users
.
Configuring addons
.
Generating initramfs
.
Running post-installation scripts
.
        Use of this product is subject to the license agreement found at /usr/share/centos-release/EULA
 
        Installation complete.  Press return to quit
```

Note: If the VM turned off instead of rebooting itself, you can bring it back with 'virsh' (hit _Enter_ in the connected console to see the login prompt):
```
# virsh start centos-master
Domain centos-master started
 
# virsh console centos-master
Connected to domain centos-master
Escape character is ^]
 
CentOS Linux 7 (AltArch)
Kernel 4.5.0-19.el7.aarch64 on an aarch64
 
localhost login:
```

Log-in **as root** to your new VM and examine it:
```
[root@localhost ~]# cat /etc/redhat-release
CentOS Linux release 7.3.1611 (AltArch)
 
[root@localhost ~]# cat /proc/cpuinfo
processor       : 0
BogoMIPS        : 500.00
Features        : fp asimd evtstrm aes pmull sha1 sha2 crc32
CPU implementer : 0x41
CPU architecture: 8
CPU variant     : 0x1
CPU part        : 0xd07
CPU revision    : 2
 
processor       : 1
BogoMIPS        : 500.00
Features        : fp asimd evtstrm aes pmull sha1 sha2 crc32
CPU implementer : 0x41
CPU architecture: 8
CPU variant     : 0x1
CPU part        : 0xd07
CPU revision    : 2
 
[root@localhost ~]# free
              total        used        free      shared  buff/cache   available
Mem:        2002816      180480      910016       11712      912320     1701760
Swap:       2098112           0     2098112
[root@localhost ~]# df -h
Filesystem      Size  Used Avail Use% Mounted on
devtmpfs        714M     0  714M   0% /dev
tmpfs           978M     0  978M   0% /dev/shm
tmpfs           978M   12M  967M   2% /run
tmpfs           978M     0  978M   0% /sys/fs/cgroup
/dev/sda4        18G  1.1G   16G   7% /
/dev/sda2      1014M  117M  898M  12% /boot
/dev/sda1       200M  7.7M  193M   4% /boot/efi
tmpfs           196M     0  196M   0% /run/user/0
 
[root@localhost ~]# ifconfig
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        ether 52:54:00:08:91:cd  txqueuelen 1000  (Ethernet)
        RX packets 2647  bytes 137644 (134.4 KiB)
        RX errors 0  dropped 3  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
 
lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1  (Local Loopback)
        RX packets 512  bytes 44544 (43.5 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 512  bytes 44544 (43.5 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
 
[root@localhost ~]#
```
As you can see, network is not working, let's start it by typing 'dhclient eth0' command:
```
[root@localhost ~]# dhclient eth0
[root@localhost ~]# ifconfig
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.122.57  netmask 255.255.255.0  broadcast 192.168.122.255
        inet6 fe80::5054:ff:fe08:91cd  prefixlen 64  scopeid 0x20<link>
        ether 52:54:00:08:91:cd  txqueuelen 1000  (Ethernet)
        RX packets 3041  bytes 160388 (156.6 KiB)
        RX errors 0  dropped 3  overruns 0  frame 0
        TX packets 29  bytes 3921 (3.8 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
 
lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1  (Local Loopback)
        RX packets 524  bytes 45452 (44.3 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 524  bytes 45452 (44.3 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
 
[root@localhost ~]#
```
Let's update it:
```
[root@localhost ~]# yum update
Loaded plugins: fastestmirror, langpacks
base                                                     | 3.8 kB     00:00    
extras                                                   | 3.0 kB     00:00    
updates                                                  | 3.0 kB     00:00    
(1/4): extras/7/aarch64/primary_db                         |  96 kB   00:00    
(2/4): base/7/aarch64/group_gz                             | 141 kB   00:02    
(3/4): base/7/aarch64/primary_db                           | 3.9 MB   00:02    
(4/4): updates/7/aarch64/primary_db                        | 563 kB   00:04    
Determining fastest mirrors
Resolving Dependencies
--> Running transaction check
---> Package NetworkManager.aarch64 1:1.4.0-12.el7 will be updated
---> Package NetworkManager.aarch64 1:1.4.0-14.el7_3 will be an update
---> Package NetworkManager-libnm.aarch64 1:1.4.0-12.el7 will be updated
---> Package NetworkManager-libnm.aarch64 1:1.4.0-14.el7_3 will be an update
---> Package NetworkManager-team.aarch64 1:1.4.0-12.el7 will be updated
---> Package NetworkManager-team.aarch64 1:1.4.0-14.el7_3 will be an update
---> Package NetworkManager-tui.aarch64 1:1.4.0-12.el7 will be updated
---> Package NetworkManager-tui.aarch64 1:1.4.0-14.el7_3 will be an update
---> Package bash.aarch64 0:4.2.46-20.el7_2 will be updated
---> Package bash.aarch64 0:4.2.46-21.el7_3 will be an update
---> Package bind-libs.aarch64 32:9.9.4-37.el7 will be updated
---> Package bind-libs.aarch64 32:9.9.4-38.el7_3.1 will be an update
---> Package bind-libs-lite.aarch64 32:9.9.4-37.el7 will be updated
---> Package bind-libs-lite.aarch64 32:9.9.4-38.el7_3.1 will be an update
---> Package bind-license.noarch 32:9.9.4-37.el7 will be updated
---> Package bind-license.noarch 32:9.9.4-38.el7_3.1 will be an update
---> Package bind-utils.aarch64 32:9.9.4-37.el7 will be updated
---> Package bind-utils.aarch64 32:9.9.4-38.el7_3.1 will be an update
---> Package chrony.aarch64 0:2.1.1-3.el7.centos will be updated
---> Package chrony.aarch64 0:2.1.1-4.el7.centos will be an update
.
.
.
Transaction Summary
================================================================================
Install   1 Package
Upgrade  58 Packages
 
Total download size: 74 M
Is this ok [y/d/N]: y
Downloading packages:
Delta RPMs disabled because /usr/bin/applydeltarpm not installed.
warning: /var/cache/yum/aarch64/7/updates/packages/NetworkManager-1.4.0-14.el7_3.aarch64.rpm: Header V4 RSA/SHA1 Signature, key ID 305d49d6: NOKEY
Public key for NetworkManager-1.4.0-14.el7_3.aarch64.rpm is not installed
(1/59): NetworkManager-1.4.0-14.el7_3.aarch64.rpm          | 2.4 MB   00:01    
(2/59): NetworkManager-team-1.4.0-14.el7_3.aarch64.rpm     | 145 kB   00:00    
(3/59): NetworkManager-tui-1.4.0-14.el7_3.aarch64.rpm      | 216 kB   00:00    
(4/59): bash-4.2.46-21.el7_3.aarch64.rpm                   | 981 kB   00:00    
(5/59): bind-libs-9.9.4-38.el7_3.1.aarch64.rpm             | 928 kB   00:00
.
.
.
(57/59): vim-minimal-7.4.160-1.el7_3.1.aarch64.rpm         | 394 kB   00:00    
(58/59): xfsprogs-4.5.0-9.el7_3.aarch64.rpm                | 885 kB   00:00    
(59/59): systemd-219-30.el7_3.6.aarch64.rpm                | 4.8 MB   00:12    
--------------------------------------------------------------------------------
Total                                              1.9 MB/s |  74 MB  00:39    
Retrieving key from file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
Importing GPG key 0xF4A80EB5:
 Userid     : "CentOS-7 Key (CentOS 7 Official Signing Key) <security@centos.org>"
 Fingerprint: 6341 ab27 53d7 8a78 a7c2 7bb1 24c6 a8a7 f4a8 0eb5
 Package    : centos-release-7-3.1611.el7.centos.altarch.aarch64 (@anaconda)
 From       : /etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7
Is this ok [y/N]: y
Retrieving key from file:///etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7-aarch64
Importing GPG key 0x305D49D6:
 Userid     : "CentOS AltArch SIG - AArch64 (http://wiki.centos.org/SpecialInterestGroup/AltArch/AArch64) <security@centos.org>"
 Fingerprint: ef8f 3ca6 6efd f32b 36cd adf7 6c7c b6ef 305d 49d6
 Package    : centos-release-7-3.1611.el7.centos.altarch.aarch64 (@anaconda)
 From       : /etc/pki/rpm-gpg/RPM-GPG-KEY-CentOS-7-aarch64
Is this ok [y/N]: y
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Updating   : 32:bind-license-9.9.4-38.el7_3.1.noarch                    1/117
  Updating   : tzdata-2016j-1.el7.noarch                                  2/117
  Updating   : bash-4.2.46-21.el7_3.aarch64                               3/117
.
.
.
  vim-filesystem.aarch64 2:7.4.160-1.el7_3.1                                   
  vim-minimal.aarch64 2:7.4.160-1.el7_3.1                                      
  xfsprogs.aarch64 0:4.5.0-9.el7_3                                             
 
Complete!
[root@localhost ~]#
```
Let's install **epel-release**:
```
[root@localhost ~]# yum install epel-release
Loaded plugins: fastestmirror, langpacks
Loading mirror speeds from cached hostfile
Resolving Dependencies
--> Running transaction check
---> Package epel-release.noarch 0:7-9 will be installed
--> Finished Dependency Resolution
 
Dependencies Resolved
 
================================================================================
 Package                Arch             Version         Repository        Size
================================================================================
Installing:
 epel-release           noarch           7-9             extras            14 k
 
Transaction Summary
================================================================================
Install  1 Package
 
Total download size: 14 k
Installed size: 24 k
Is this ok [y/d/N]: y
Downloading packages:
epel-release-7-9.noarch.rpm                                |  14 kB   00:00    
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Installing : epel-release-7-9.noarch                                      1/1
  Verifying  : epel-release-7-9.noarch                                      1/1
 
Installed:
  epel-release.noarch 0:7-9                                                    
 
Complete!
[root@localhost ~]#
```
Let's install **TFTP server** and **DHCP server** too:
```
[root@localhost ~]# yum install tftp-server dhcp
Loaded plugins: fastestmirror, langpacks
epel/aarch64/metalink                                    |  23 kB     00:00    
epel                                                     | 4.3 kB     00:00    
(1/3): epel/aarch64/group_gz                               | 170 kB   00:01    
(2/3): epel/aarch64/primary_db                             | 4.1 MB   00:02    
(3/3): epel/aarch64/updateinfo                             | 734 kB   00:02    
Loading mirror speeds from cached hostfile
 * epel: mirrors.coreix.net
Resolving Dependencies
--> Running transaction check
---> Package dhcp.aarch64 12:4.2.5-47.el7.centos will be installed
---> Package tftp-server.aarch64 0:5.2-13.el7 will be installed
--> Finished Dependency Resolution
 
Dependencies Resolved
 
================================================================================
 Package           Arch          Version                       Repository  Size
================================================================================
Installing:
 dhcp              aarch64       12:4.2.5-47.el7.centos        base       491 k
 tftp-server       aarch64       5.2-13.el7                    base        43 k
 
Transaction Summary
================================================================================
Install  2 Packages
 
Total download size: 534 k
Installed size: 1.5 M
Is this ok [y/d/N]: y
Downloading packages:
(1/2): tftp-server-5.2-13.el7.aarch64.rpm                  |  43 kB   00:00    
(2/2): dhcp-4.2.5-47.el7.centos.aarch64.rpm                | 491 kB   00:01    
--------------------------------------------------------------------------------
Total                                              406 kB/s | 534 kB  00:01    
Running transaction check
Running transaction test
Transaction test succeeded
Running transaction
  Installing : tftp-server-5.2-13.el7.aarch64                               1/2
  Installing : 12:dhcp-4.2.5-47.el7.centos.aarch64                          2/2
  Verifying  : 12:dhcp-4.2.5-47.el7.centos.aarch64                          1/2
  Verifying  : tftp-server-5.2-13.el7.aarch64                               2/2
 
Installed:
  dhcp.aarch64 12:4.2.5-47.el7.centos      tftp-server.aarch64 0:5.2-13.el7    
 
Complete!
 
[root@localhost ~]# rpm -ql dhcp
/etc/NetworkManager
/etc/NetworkManager/dispatcher.d
/etc/NetworkManager/dispatcher.d/12-dhcpd
/etc/dhcp
/etc/dhcp/dhcpd.conf
/etc/dhcp/dhcpd6.conf
/etc/openldap/schema/dhcp.schema
/etc/sysconfig/dhcpd
/usr/bin/omshell
/usr/lib/systemd/system/dhcpd.service
/usr/lib/systemd/system/dhcpd6.service
/usr/lib/systemd/system/dhcrelay.service
/usr/sbin/dhcpd
/usr/sbin/dhcrelay
/usr/share/doc/dhcp-4.2.5
/usr/share/doc/dhcp-4.2.5/dhcpd.conf.example
/usr/share/doc/dhcp-4.2.5/dhcpd6.conf.example
/usr/share/doc/dhcp-4.2.5/ldap
/usr/share/doc/dhcp-4.2.5/ldap/README.ldap
/usr/share/doc/dhcp-4.2.5/ldap/dhcp.schema
/usr/share/doc/dhcp-4.2.5/ldap/dhcpd-conf-to-ldap
/usr/share/man/man1/omshell.1.gz
/usr/share/man/man5/dhcpd.conf.5.gz
/usr/share/man/man5/dhcpd.leases.5.gz
/usr/share/man/man8/dhcpd.8.gz
/usr/share/man/man8/dhcrelay.8.gz
/usr/share/systemtap/tapset/dhcpd.stp
/var/lib/dhcpd
/var/lib/dhcpd/dhcpd.leases
/var/lib/dhcpd/dhcpd6.leases
 
[root@localhost ~]# rpm -ql tftp-server
/etc/xinetd.d/tftp
/usr/lib/systemd/system/tftp.service
/usr/lib/systemd/system/tftp.socket
/usr/sbin/in.tftpd
/usr/share/doc/tftp-server-5.2
/usr/share/doc/tftp-server-5.2/CHANGES
/usr/share/doc/tftp-server-5.2/README
/usr/share/doc/tftp-server-5.2/README.security
/usr/share/man/man8/in.tftpd.8.gz
/usr/share/man/man8/tftpd.8.gz
/var/lib/tftpboot
 
[root@localhost ~]#
```
To make our life easier, let's make _/tftpboot_ symlink:
```
[root@localhost ~]# ln -s /var/lib/tftpboot /tftpboot
[root@localhost ~]#
```
...and make **TFTP server** work by default:
```
[root@localhost ~]# perl -pi -e "s/^\s+disable\s+= yes/ disable = no/" /etc/xinetd.d/tftp
[root@localhost ~]# cat /etc/xinetd.d/tftp |grep disable
 disable = no
[root@localhost ~]# systemctl enable xinetd.service
[root@localhost ~]# systemctl restart xinetd.service
[root@localhost ~]#
```
Now disable **SELinux**, edit _/etc/selinux/config_ file and set 'SELINUX=disabled', e.g.:
```
# This file controls the state of SELinux on the system.
# SELINUX= can take one of these three values:
#     enforcing - SELinux security policy is enforced.
#     permissive - SELinux prints warnings instead of enforcing.
#     disabled - No SELinux policy is loaded.
SELINUX=disabled
# SELINUXTYPE= can take one of three two values:
#     targeted - Targeted processes are protected,
#     minimum - Modification of targeted policy. Only selected processes are protected.
#     mls - Multi Level Security protection.
SELINUXTYPE=targeted
```
Now, let's shut it down so one more network interface could be added:
```
[root@localhost ~]# shutdown -h now
[  OK  ] Stopped target Timers.
         Deactivating swap /dev/disk/by-uuid...4-611e-4b4c-bd16-3330305ca841...
[  OK  ] Stopped target Network is Online.
[  OK  ] Stopped Dump dmesg to /var/log/dmesg.
         Stopping Dump dmesg to /var/log/dmesg...
[  OK  ] Stopped target Multi-User System.
.
.
.
[ 8383.571382] sd 0:0:0:0: [sda] Synchronizing SCSI cache
[ 8383.573034] reboot: Power down
#
```
Now, we're back in the _host system_ shell.

Let's see what VM's are installed, _centos-master_ should be on the list and it should be shut off:
```
# virsh list --all
 Id    Name                           State
----------------------------------------------------
 -     centos-master                  shut off
```
Let's edit its configuration (**vim** editor will be started!):
```
# virsh edit centos-master
<domain type='kvm'>
  <name>centos-master</name>
  <uuid>7aa3fd1f-b5f4-48ab-a9e1-7760d88c77fe</uuid>
  <memory unit='KiB'>2097152</memory>
  <currentMemory unit='KiB'>2097152</currentMemory>
  <vcpu placement='static'>2</vcpu>
  <os>
    <type arch='aarch64' machine='virt'>hvm</type>
    <loader readonly='yes' type='pflash'>/usr/share/edk2.git/aarch64/QEMU_EFI-pflash.raw</loader>
    <nvram>/var/lib/libvirt/qemu/nvram/centos-master_VARS.fd</nvram>
    <boot dev='hd'/>
  </os>
  <features>
    <acpi/>
    <apic/>
    <pae/>
  </features>
  <cpu mode='host-passthrough'/>
  <clock offset='utc'/>
  <on_poweroff>destroy</on_poweroff>
  <on_reboot>restart</on_reboot>
  <on_crash>restart</on_crash>
  <devices>
    <emulator>/usr/bin/qemu-system-aarch64</emulator>
    <disk type='file' device='disk'>
      <driver name='qemu' type='qcow2'/>
      <source file='/var/lib/libvirt/images/centos-master.img'/>
      <target dev='sda' bus='scsi'/>
      <address type='drive' controller='0' bus='0' target='0' unit='0'/>
    </disk>
    <disk type='block' device='cdrom'>
      <driver name='qemu' type='raw'/>
      <target dev='sdb' bus='scsi'/>
      <readonly/>
      <address type='drive' controller='0' bus='0' target='0' unit='1'/>
    </disk>
    <controller type='scsi' index='0' model='virtio-scsi'>
      <address type='virtio-mmio'/>
    </controller>
    <interface type='network'>
      <mac address='52:54:00:08:91:cd'/>
      <source network='default'/>
      <model type='virtio'/>
      <address type='virtio-mmio'/>
    </interface>
    <serial type='pty'>
      <target port='0'/>
    </serial>
    <console type='pty'>
      <target type='serial' port='0'/>
    </console>
  </devices>
</domain>
```
Notice the 'interface type='network'' node. We need to add one more node below this one for our shared bridge (_br1_):
```
<interface type='bridge'>
  <mac address='de:ad:be:ef:00:01'/>
  <source bridge='br1'/>
  <model type='virtio'/>
  <address type='virtio-mmio'/>
</interface> 
```

Note: Carefully select **MAC address** to avoid conflicts in your network! Change _de:ad:be:ef:00:01_ to something randomly picked that was not used before.

After the change:
```
<domain type='kvm'>
  <name>centos-master</name>
  <uuid>7aa3fd1f-b5f4-48ab-a9e1-7760d88c77fe</uuid>
  <memory unit='KiB'>2097152</memory>
  <currentMemory unit='KiB'>2097152</currentMemory>
  <vcpu placement='static'>2</vcpu>
  <os>
    <type arch='aarch64' machine='virt'>hvm</type>
    <loader readonly='yes' type='pflash'>/usr/share/edk2.git/aarch64/QEMU_EFI-pflash.raw</loader>
    <nvram>/var/lib/libvirt/qemu/nvram/centos-master_VARS.fd</nvram>
    <boot dev='hd'/>
  </os>
  <features>
    <acpi/>
    <apic/>
    <pae/>
  </features>
  <cpu mode='host-passthrough'/>
  <clock offset='utc'/>
  <on_poweroff>destroy</on_poweroff>
  <on_reboot>restart</on_reboot>
  <on_crash>restart</on_crash>
  <devices>
    <emulator>/usr/bin/qemu-system-aarch64</emulator>
    <disk type='file' device='disk'>
      <driver name='qemu' type='qcow2'/>
      <source file='/var/lib/libvirt/images/centos-master.img'/>
      <target dev='sda' bus='scsi'/>
      <address type='drive' controller='0' bus='0' target='0' unit='0'/>
    </disk>
    <disk type='block' device='cdrom'>
      <driver name='qemu' type='raw'/>
      <target dev='sdb' bus='scsi'/>
      <readonly/>
      <address type='drive' controller='0' bus='0' target='0' unit='1'/>
    </disk>
    <controller type='scsi' index='0' model='virtio-scsi'>
      <address type='virtio-mmio'/>
    </controller>
    <interface type='network'>
      <mac address='52:54:00:08:91:cd'/>
      <source network='default'/>
      <model type='virtio'/>
      <address type='virtio-mmio'/>
    </interface>
    <interface type='bridge'>
      <mac address='de:ad:be:ef:00:01'/>
      <source bridge='br1'/>
      <model type='virtio'/>
      <address type='virtio-mmio'/>
    </interface>
    <serial type='pty'>
      <target port='0'/>
    </serial>
    <console type='pty'>
      <target type='serial' port='0'/>
    </console>
  </devices>
</domain>
```
Save the changes and quit the editor (_:wq_).

Start the VM again and connect to its console (press _Enter_ if the login prompt doesn't appear; remember that you can return to your _host machine_ shell at any time by pressing _Ctrl+]_):
```
# virsh start centos-master
Domain centos-master started
 
# virsh list --all
 Id    Name                           State
----------------------------------------------------
  1    centos-master                  running
 
# virsh console centos-master
Connected to domain centos-master
Escape character is ^]
.
.
.
CentOS Linux 7 (AltArch)
Kernel 4.5.0-20.el7.aarch64 on an aarch64
 
localhost login:
```
Log-in **as root** and check the network settings:
```
[root@localhost ~]# ifconfig
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        ether de:ad:be:ef:00:01  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
 
eth1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.122.57  netmask 255.255.255.0  broadcast 192.168.122.255
        inet6 fe80::b68e:a09b:33e9:a80d  prefixlen 64  scopeid 0x20<link>
        ether 52:54:00:08:91:cd  txqueuelen 1000  (Ethernet)
        RX packets 337  bytes 20607 (20.1 KiB)
        RX errors 0  dropped 2  overruns 0  frame 0
        TX packets 76  bytes 6741 (6.5 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
 
lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1  (Local Loopback)
        RX packets 72  bytes 6256 (6.1 KiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 72  bytes 6256 (6.1 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

[root@localhost ~]#
```
This time the network is up and running (this time on interface _eth1_). If not, try to start it manually by typing 'dhclient eth1' command.

Note: The IP on the _eth1_ interface (in our example 192.168.122.57) should be pingable from your _host machine_ and the **SSH server** is already running in the VM. You can exit this shell session (_Ctrl+d_), return to the _host machine_ shell (_Ctrl+]_), give up root session (again, _Ctrl+d_) and log-in to the VM using 'ssh' from your regular user account, which is much appreciated:
```
$ ping -c 3 192.168.122.57
PING 192.168.122.57 (192.168.122.57) 56(84) bytes of data.
64 bytes from 192.168.122.57: icmp_seq=1 ttl=64 time=0.239 ms
64 bytes from 192.168.122.57: icmp_seq=2 ttl=64 time=0.135 ms
64 bytes from 192.168.122.57: icmp_seq=3 ttl=64 time=0.130 ms
 
--- 192.168.122.57 ping statistics ---
3 packets transmitted, 3 received, 0% packet loss, time 1999ms
rtt min/avg/max/mdev = 0.130/0.168/0.239/0.050 ms
 
$ ssh -l root 192.168.122.57
The authenticity of host '192.168.122.57 (192.168.122.57)' can't be established.
ECDSA key fingerprint is SHA256:dVfetzvCU76JTDqYn34moB6wbHb+UOjR/MgqiUTY5qE.
ECDSA key fingerprint is MD5:01:a0:11:35:a6:f0:b1:4b:43:29:95:0c:88:83:19:58.
Are you sure you want to continue connecting (yes/no)? yes
Warning: Permanently added '192.168.122.57' (ECDSA) to the list of known hosts.
root@192.168.122.57's password:
Last login: Wed Feb 15 18:19:26 2017
[root@localhost ~]# w
 18:31:28 up 20 min,  1 user,  load average: 0.00, 0.01, 0.05
USER     TTY      FROM             LOGIN@   IDLE   JCPU   PCPU WHAT
root     pts/0    gateway          18:31    0.00s  0.06s  0.01s w
[root@localhost ~]#
```

Make sure that **SELinux** is actually disabled:
```
[root@localhost ~]# sestatus
SELinux status:                 disabled
[root@localhost ~]#
```

## Disable firewall

We want this VM to act as a gateway for our cluster of slave VMs. Unfortunately, firewall prevents this ability, so let's turn it down (note that this follows OpenHPC recommendations for the master node):
```
[root@localhost ~]# systemctl disable firewalld.service
Removed symlink /etc/systemd/system/dbus-org.fedoraproject.FirewallD1.service.
Removed symlink /etc/systemd/system/basic.target.wants/firewalld.service.
[root@localhost ~]# systemctl stop firewalld.service
[  722.487286] Ebtables v2.0 unregistered
[root@localhost ~]# iptables-save
[root@localhost ~]#
```
With firewall rules wiped out, 'iptables-save' should produce empty output.

## Create slave VMs

Now it's time to create a slave VMs. Since we plan to create more of them, it's better to use 'virt-clone' instead of 'virt-install'.

In your _host machine_ create _/tmp/netbooted.xml_ file with the following content:
```
<domain type='kvm' id='0'>
  <name>netbooted</name>
  <uuid>6bfb1d21-1a6d-4027-ba9c-0ba8dfa2dd7d</uuid>
  <memory unit='KiB'>4194304</memory>
  <currentMemory unit='KiB'>2097152</currentMemory>
  <vcpu placement='static'>2</vcpu>
  <resource>
    <partition>/machine</partition>
  </resource>
  <os>
    <type arch='aarch64' machine='virt'>hvm</type>
    <loader readonly='yes' type='rom'>/usr/share/edk2.git/aarch64/QEMU_EFI.fd</loader>
    <nvram template='/usr/share/edk2.git/aarch64/QEMU_VARS.fd'/>
    <boot dev='network'/>
  </os>
  <features>
    <acpi/>
    <apic/>
    <pae/>
  </features>
  <cpu mode='host-passthrough'/>
  <clock offset='utc'/>
  <on_poweroff>destroy</on_poweroff>
  <on_reboot>restart</on_reboot>
  <on_crash>restart</on_crash>
  <devices>
    <emulator>/usr/bin/qemu-system-aarch64</emulator>
    <interface type='bridge'>
      <mac address='de:ad:be:ef:00:00'/>
      <source bridge='br1'/>
      <target dev='vnet2'/>
      <model type='virtio'/>
      <alias name='net0'/>
      <address type='virtio-mmio'/>
    </interface>
    <serial type='pty'>
      <source path='/dev/pts/3'/>
      <target port='0'/>
      <alias name='serial0'/>
    </serial>
    <console type='pty' tty='/dev/pts/3'>
      <source path='/dev/pts/3'/>
      <target type='serial' port='0'/>
      <alias name='serial0'/>
    </console>
  </devices>
  <seclabel type='dynamic' model='selinux' relabel='yes'>
    <label>system_u:system_r:svirt_t:s0:c362,c960</label>
    <imagelabel>system_u:object_r:svirt_image_t:s0:c362,c960</imagelabel>
  </seclabel>
</domain>
```

Note: Don't reduce the amount of VM memory, with _warewulf_ provisioning _wget_ will fail silently at _initramfs_ stage when there's not enough ramdisk space causing mysterious problems. The 4194304 value turned out to be sufficient for the experiments.

Note: The configuration file above does not define any storage for this slave VM!

Execute (**as root**) 'virt-clone' command as follows:
```
# virt-clone --original-xml /tmp/netbooted.xml --name netbooted1
 
Clone 'netbooted1' created successfully.
 
# virsh list --all
 Id    Name                           State
----------------------------------------------------
 25    centos-master                  running
 -     netbooted1                     shut off
```
Have a quick look at the new VM configuration XML:
```
# virsh dumpxml netbooted1
<domain type='kvm'>
  <name>netbooted1</name>
  <uuid>b85c64fb-2203-4b49-bed0-23af465e3cdc</uuid>
  <memory unit='KiB'>4194304</memory>
  <currentMemory unit='KiB'>2097152</currentMemory>
  <vcpu placement='static'>2</vcpu>
  <resource>
    <partition>/machine</partition>
  </resource>
  <os>
    <type arch='aarch64' machine='virt'>hvm</type>
    <loader readonly='yes' type='rom'>/usr/share/edk2.git/aarch64/QEMU_EFI.fd</loader>
    <nvram template='/usr/share/edk2.git/aarch64/QEMU_VARS.fd'/>
    <boot dev='network'/>
  </os>
  <features>
    <acpi/>
    <apic/>
    <pae/>
  </features>
  <cpu mode='host-passthrough'/>
  <clock offset='utc'/>
  <on_poweroff>destroy</on_poweroff>
  <on_reboot>restart</on_reboot>
  <on_crash>restart</on_crash>
  <devices>
    <emulator>/usr/bin/qemu-system-aarch64</emulator>
    <interface type='bridge'>
      <mac address='52:54:00:d4:6d:f6'/>
      <source bridge='br1'/>
      <model type='virtio'/>
      <address type='virtio-mmio'/>
    </interface>
    <serial type='pty'>
      <target port='0'/>
    </serial>
    <console type='pty'>
      <target type='serial' port='0'/>
    </console>
  </devices>
  <seclabel type='dynamic' model='selinux' relabel='yes'/>
</domain>
#
```
As you can see, 'virt-clone' did the clever thing and changed **uuid** and **MAC address** (of the interface backed by shared _br1_ bridge) to some random (possibly unique) values. Write down this **MAC address**, you will need it later.

Now repeat the same steps for the second slave VM:
```
# virt-clone --original-xml /tmp/netbooted.xml --name netbooted2
 
Clone 'netbooted1' created successfully.
 
# virsh list --all
 Id    Name                           State
----------------------------------------------------
 25    centos-master                  running
 -     netbooted1                     shut off
 -     netbooted2                     shut off
# virsh dumpxml netbooted2
<domain type='kvm'>
  <name>netbooted2</name>
  <uuid>71c2dd15-88fa-4761-aa6c-61c33a476b52</uuid>
  <memory unit='KiB'>4194304</memory>
  <currentMemory unit='KiB'>2097152</currentMemory>
  <vcpu placement='static'>2</vcpu>
  <resource>
    <partition>/machine</partition>
  </resource>
  <os>
    <type arch='aarch64' machine='virt-2.6'>hvm</type>
    <loader readonly='yes' type='rom'>/usr/share/edk2.git/aarch64/QEMU_EFI.fd</loader>
    <nvram template='/usr/share/edk2.git/aarch64/QEMU_VARS.fd'/>
    <boot dev='network'/>
  </os>
  <features>
    <acpi/>
    <apic/>
    <pae/>
    <gic version='2'/>
  </features>
  <cpu mode='host-passthrough'/>
  <clock offset='utc'/>
  <on_poweroff>destroy</on_poweroff>
  <on_reboot>restart</on_reboot>
  <on_crash>restart</on_crash>
  <devices>
    <emulator>/usr/bin/qemu-system-aarch64</emulator>
    <controller type='pci' index='0' model='pcie-root'/>
    <interface type='bridge'>
      <mac address='52:54:00:f8:85:84'/>
      <source bridge='br1'/>
      <model type='virtio'/>
      <address type='virtio-mmio'/>
    </interface>
    <serial type='pty'>
      <target port='0'/>
    </serial>
    <console type='pty'>
      <target type='serial' port='0'/>
    </console>
  </devices>
  <seclabel type='dynamic' model='selinux' relabel='yes'/>
</domain>
#
```
Again, write down the **MAC address**, you will need it later.

## Configure eth0

Let's assume local addresses for the internal cluster network 192.168.0.0/24 (mask 255.255.255.0) on _eth0_ with the internal IP address of the master node 192.168.0.1 holding name _centos-master_ and compute nodes named _netbooted1_, _netbooted2_, ...

Install **NetworkManager-tui** (network configurator that can be used in the text console):
```
[root@localhost ~]# yum install NetworkManager-tui
.
.
.
Comlpete!
[root@localhost ~]#
```
Execute 'nmtui' command, a menu should appear:
```
┌─┤ NetworkManager TUI ├──┐
│                         │
│ Please select an option │
│                         │
│ Edit a connection       │
│ Activate a connection   │
│ Set system hostname     │
│                         │
│ Quit                    │
│                         │
│                    <OK> │
│                         │
└─────────────────────────┘
```
Select 'Edit a connection' option:
```
┌───────────────────────────────────────┐
│                                       │
│ ┌─────────────────────────┐           │
│ │ Ethernet                │ <Add>     │
│ │   Wired connection 1  ▒ │           │
│ │   eth0                ▒ │ <Edit...> │
│ │                       ▒ │           │
│ │                       ▒ │ <Delete>  │
│ │                       ▒ │           │
│ │                       ▒ │           │
│ │                       ▒ │           │
│ │                       ▒ │           │
│ │                       ▒ │           │
│ │                       ▒ │           │
│ │                       ▒ │           │
│ │                       ▒ │           │
│ │                       ▒ │           │
│ │                         │           │
│ │                         │ <Back>    │
│ └─────────────────────────┘           │
│                                       │
└───────────────────────────────────────┘
```
Mark 'eth0' and select 'Edit...' option:
```
┌───────────────────────────┤ Edit Connection ├───────────────────────────┐
│                                                                         │
│         Profile name eth0____________________________________           │
│               Device eth0 (52:54:00:BE:EF:01)________________           │
│                                                                         │
│ - ETHERNET                                                    <Show>    │
│                                                                         │
│ - IPv4 CONFIGURATION <Automatic>                              <Show>    │
│ - IPv6 CONFIGURATION <Automatic>                              <Show>    │
│                                                                         │
│ [ ] Automatically connect                                               │
│ [X] Available to all users                                              │
│                                                                         │
│                                                           <Cancel> <OK> │
│                                                                         │
│                                                                         │
│                                                                         │
│                                                                         │
│                                                                         │
│                                                                         │
│                                                                         │
└─────────────────────────────────────────────────────────────────────────┘
```
Configure static IP address (192.168.0.1) and tick 'Automatically connect' box:
```
┌───────────────────────────┤ Edit Connection ├───────────────────────────┐
│                                                                         │
│         Profile name eth0____________________________________           │
│               Device eth0 (52:54:00:BE:EF:01)________________           │
│                                                                         │
│ - ETHERNET                                                    <Show>    │
│                                                                         │
│ + IPv4 CONFIGURATION <Manual>                                 <Hide>    │
│ |          Addresses 192.168.0.1/24___________ <Remove>                 │
│ |                    <Add...>                                           │
│ |            Gateway _________________________                          │
│ |        DNS servers <Add...>                                           │
│ |     Search domains <Add...>                                           │
│ |                                                                       │
│ |            Routing (No custom routes) <Edit...>                       │
│ | [X] Never use this network for default route                          │
│ | [X] Ignore automatically obtained routes                              │
│ |                                                                       │
│ | [X] Require IPv4 addressing for this connection                       │
│ \                                                                       │
│                                                                         │
│ - IPv6 CONFIGURATION <Ignore>                                 <Show>    │
│                                                                         │
│ [X] Automatically connect                                               │
│ [X] Available to all users                                              │
│                                                                         │
│                                                           <Cancel> <OK> │
└─────────────────────────────────────────────────────────────────────────┘
```
Select 'OK' and navigate to quit the configurator. Now 'ifconfig' should show both interfaces up and running:
```
[root@localhost ~]# ifconfig
eth0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.0.1  netmask 255.255.255.0  broadcast 192.168.0.255
        inet6 fe80::5054:ff:febe:ef01  prefixlen 64  scopeid 0x20<link>
        ether 52:54:00:be:ef:01  txqueuelen 1000  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 26  bytes 3548 (3.4 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
 
eth1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.122.57  netmask 255.255.255.0  broadcast 192.168.122.255
        inet6 fe80::b68e:a09b:33e9:a80d  prefixlen 64  scopeid 0x20<link>
        ether 52:54:00:08:91:cd  txqueuelen 1000  (Ethernet)
        RX packets 337  bytes 20607 (20.1 KiB)
        RX errors 0  dropped 2  overruns 0  frame 0
        TX packets 76  bytes 6741 (6.5 KiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
 
lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1  (Local Loopback)
        RX packets 50785  bytes 11283916 (10.7 MiB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 50785  bytes 11283916 (10.7 MiB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
 
[root@localhost ~]#
```
Update _/etc/hosts_ file:
```
[root@localhost ~]# echo "192.168.0.1 centos-master" >>/etc/hosts
[root@localhost ~]#
```

Note: This configuration should survive reboot.

## Install OpenHPC (with Warewulf setup for master node)

Let's install OpenHPC repository in _master node_ virtual machine (adjust **CentOS** version in the URL) with **ohpc-base** and **ohpc-warewulf**:
```
[root@localhost ~]# rpm -ivh https://github.com/openhpc/ohpc/releases/download/v1.3.GA/ohpc-release-1.3-1.el7.aarch64.rpm
Retrieving https://github.com/openhpc/ohpc/releases/download/v1.3.GA/ohpc-release-1.3-1.el7.aarch64.rpm
Preparing...                          ################################# [100%]
Updating / installing...
   1:ohpc-release-1.3-1.el7           ################################# [100%]
[root@localhost ~]# yum -y groupinstall ohpc-base
[root@localhost ~]# yum -y groupinstall ohpc-warewulf
[root@localhost ~]#
```

Note: The **epel-release** package should be already installed before you install OpenHPC repository metadata.

Before we start any of the services, the host name must be set properly, otherwise **SLURM** will not work:
```
[root@localhost ~]# hostnamectl set-hostname centos-master
[root@localhost ~]#
```
Quit the shell session and login again so the fresh shell session could use the proper host name.
Enable **database server** and **http server**:
```
[root@centos-master ~]# systemctl enable mariadb.service
[root@centos-master ~]# systemctl restart mariadb.service
[root@centos-master ~]# systemctl enable httpd.service
[root@centos-master ~]# systemctl restart httpd.service
[root@centos-master ~]#
```

### Build initial minimal rootfs image for the compute (slave) node

Populate directory structure on the master host that will represent the rootfs of the slave host (using _/usr/libexec/warewulf/wwmkchroot/centos-7.tmpl_ template):
```
[root@centos-master ~]# export CHROOT=/opt/ohpc/admin/images/centos7.3
[root@centos-master ~]# YUM_MIRROR=http://mirror.centos.org/altarch/7/os/aarch64 wwmkchroot centos-7 $CHROOT
.
.
.
Complete!
[root@centos-master ~]#
[root@centos-master ~]# yum -y --installroot=$CHROOT groupinstall ohpc-base-compute
.
.
.
Complete!
[root@centos-master ~]# cp -p /etc/resolv.conf $CHROOT/etc/resolv.conf
[root@centos-master ~]# yum -y --installroot=$CHROOT groupinstall ohpc-slurm-client
.
.
.
Complete!
[root@centos-master ~]# yum -y --installroot=$CHROOT install ntp
.
.
.
Complete!
[root@centos-master ~]# yum -y --installroot=$CHROOT install kernel
.
.
.
Complete!
[root@centos-master ~]# yum -y --installroot=$CHROOT install lmod-ohpc
.
.
.
Complete!
[root@centos-master ~]# yum -y --installroot=$CHROOT install opensm-libs
.
.
.
Complete!
[root@centos-master ~]# yum -y --installroot=$CHROOT install libibverbs
.
.
.
Complete!
[root@centos-master ~]#
```

### Some initialization steps

Do necessary initialization steps:
```
[root@centos-master ~]# wwinit database
database:     Checking to see if RPM 'mysql-server' is installed             NO
database:     Checking to see if RPM 'mariadb-server' is installed           OK
database:     Activating Systemd service: mariadb
database:      + /bin/systemctl -q enable mariadb.service                    OK
database:      + /bin/systemctl -q restart mariadb.service                   OK
database:     Database version: UNDEF (need to create database)
database:     Creating database schema                                  SUCCESS
database:     Setting the DB SCHEMA version to 1                        SUCCESS
database:     Updating database permissions for base users              SUCCESS
database:     Updating database permissions for root user               SUCCESS
Done.
[root@centos-master ~]# wwinit ssh_keys
ssh_keys:     Checking ssh keys for root                                     OK
ssh_keys:     Checking root's ssh config                                     OK
ssh_keys:     Checking for default RSA1 host key for nodes                   OK
ssh_keys:     Checking for default RSA host key for nodes                    OK
ssh_keys:     Checking for default DSA host key for nodes                    OK
ssh_keys:     Checking for default ECDSA host key for nodes                  OK
Done.
[root@centos-master ~]# cat $HOME/.ssh/cluster.pub >> $CHROOT/root/.ssh/authorized_keys
[root@centos-master ~]# echo "192.168.0.1:/home /home nfs nfsvers=3,rsize=1024,wsize=1024,cto 0 0" >> $CHROOT/etc/fstab
[root@centos-master ~]# echo "192.168.0.1:/opt/ohpc/pub /opt/ohpc/pub nfs nfsvers=3 0 0" >> $CHROOT/etc/fstab
[root@centos-master ~]# cat $CHROOT/etc/fstab
#GENERATED_ENTRIES#
tmpfs /dev/shm tmpfs defaults 0 0
devpts /dev/pts devpts gid=5,mode=620 0 0
sysfs /sys sysfs defaults 0 0
proc /proc proc defaults 0 0
192.168.0.1:/home /home nfs nfsvers=3,rsize=1024,wsize=1024,cto 0 0
192.168.0.1:/opt/ohpc/pub /opt/ohpc/pub nfs nfsvers=3 0 0
[root@centos-master ~]# perl -pi -e "s/ControlMachine=\S+/ControlMachine=centos-master/" /etc/slurm/slurm.conf
[root@centos-master ~]# echo "/home *(rw,no_subtree_check,fsid=10,no_root_squash)" >> /etc/exports
[root@centos-master ~]# echo "/opt/ohpc/pub *(ro,no_subtree_check,fsid=11)" >> /etc/exports
[root@centos-master ~]# cat /etc/exports
/home *(rw,no_subtree_check,fsid=10,no_root_squash)
/opt/ohpc/pub *(ro,no_subtree_check,fsid=11)
[root@centos-master ~]# exportfs -a
[root@centos-master ~]# systemctl enable nfs-server.service
[root@centos-master ~]# systemctl restart nfs-server.service
[root@centos-master ~]# chroot $CHROOT systemctl enable ntpd.service
[root@centos-master ~]# echo "server 192.168.0.1" >> $CHROOT/etc/ntp.conf
[root@centos-master ~]# echo "account required pam_slurm.so" >> $CHROOT/etc/pam.d/sshd
[root@centos-master ~]#
```
Edit _/etc/slurm/slurm.conf_ and change following lines:
```
Epilog=/etc/slurm/slurm.epilog.clean
NodeName=c[1-4] Sockets=2 CoresPerSocket=8 ThreadsPerCore=2 State=UNKNOWN
```
...to something more realistic (namely, let's have only two compute nodes for now), e.g.:
```
NodeName=netbooted[1-2] Sockets=1 CoresPerSocket=2 ThreadsPerCore=1 State=UNKNOWN
PartitionName=normal Nodes=netbooted[1-2] Default=YES MaxTime=24:00:00 State=UP
```
Install **nagios**:
```
[root@centos-master ~]# yum -y groupinstall ohpc-nagios
.
.
.
Complete!
[root@centos-master ~]# yum -y --installroot=$CHROOT install nagios-plugins-all-ohpc nrpe-ohpc
.
.
.
Complete!
[root@centos-master ~]# chroot $CHROOT systemctl enable nrpe.service
[root@centos-master ~]# perl -pi -e "s/^allowed_hosts=/# allowed_hosts=/" $CHROOT/etc/nagios/nrpe.cfg
[root@centos-master ~]# echo "nrpe 5666/tcp # NRPE" >> $CHROOT/etc/services
[root@centos-master ~]# echo "nrpe : 192.168.0.1 : ALLOW" >> $CHROOT/etc/hosts.allow
[root@centos-master ~]# echo "nrpe : ALL : DENY" >> $CHROOT/etc/hosts.allow
[root@centos-master ~]# chroot $CHROOT /usr/sbin/useradd -c "NRPE user for the NRPE service" -d /var/run/nrpe -r -g nrpe -s /sbin/nologin nrpe
useradd: user 'nrpe' already exists
[root@centos-master ~]# cat $CHROOT/etc/passwd |grep nrpe
nrpe:x:996:994:NRPE user for the NRPE service:/var/run/nrpe:/sbin/nologin
[root@centos-master ~]# chroot $CHROOT /usr/sbin/groupadd -r nrpe
groupadd: group 'nrpe' already exists
[root@centos-master ~]# cat $CHROOT/etc/group |grep nrpe
nrpe:x:994:
[root@centos-master ~]# mv /etc/nagios/conf.d/services.cfg.example /etc/nagios/conf.d/services.cfg
[root@centos-master ~]# mv /etc/nagios/conf.d/hosts.cfg.example /etc/nagios/conf.d/hosts.cfg
[root@centos-master ~]# perl -pi -e "s/ \/bin\/mail/ \/usr\/bin\/mailx/g" /etc/nagios/objects/commands.cfg
[root@centos-master ~]# perl -pi -e "s/nagios\@localhost/root\@centos-master/" /etc/nagios/objects/contacts.cfg
[root@centos-master ~]# echo command[check_ssh]=/usr/lib64/nagios/plugins/check_ssh localhost >> $CHROOT/etc/nagios/nrpe.cfg
[root@centos-master ~]# tail $CHROOT/etc/nagios/nrpe.cfg
#command[check_procs]=/usr/lib64/nagios/plugins/check_procs -w $ARG1$ -c $ARG2$ -s $ARG3$
 
 
 
# INCLUDE CONFIG DIRECTORY
# This directive allows you to include definitions from config files (with a
# .cfg extension) in one or more directories (with recursion).
 
include_dir=/etc/nrpe.d/
command[check_ssh]=/usr/lib64/nagios/plugins/check_ssh localhost
[root@centos-master ~]#
```
Edit _/etc/nagios/conf.d/hosts.cfg_ file, remove (or comment out) example configuration of 4 remote linux systems, and define new compute node hosts, e.g.:
```
define hostgroup {
        hostgroup_name compute
        alias compute nodes
        members netbooted1,netbooted2
}
 
define host{
        use linux-box      ; Inherit default values from a template
        host_name netbooted1    ; The name we're giving to this server
        alias netbooted1        ; A longer name for the server
        address 192.168.0.101   ; IP address of Remote Linux host
}
 
define host{
        use linux-box      ; Inherit default values from a template
        host_name netbooted2    ; The name we're giving to this server
        alias netbooted2        ; A longer name for the server
        address 192.168.0.102   ; IP address of Remote Linux host
}
```
Enable and start **nagios** (and set suid for **ping** command):
```
[root@centos-master ~]# systemctl enable nagios.service
nagios.service is not a native service, redirecting to /sbin/chkconfig.
Executing /sbin/chkconfig nagios on
[root@centos-master ~]# systemctl start nagios.service
[root@centos-master ~]# chmod u+s `which ping`
[root@centos-master ~]#
```
Install **ganglia**:
```
[root@centos-master ~]# yum -y groupinstall ohpc-ganglia
.
.
.
Complete!
[root@centos-master ~]# yum -y --installroot=$CHROOT install ganglia-gmond-ohpc
.
.
.
Complete!
[root@centos-master ~]# cp /opt/ohpc/pub/examples/ganglia/gmond.conf /etc/ganglia/gmond.conf
cp: overwrite '/etc/ganglia/gmond.conf'? y
[root@centos-master ~]# perl -pi -e "s/<sms>/centos-master/" /etc/ganglia/gmond.conf
[root@centos-master ~]# cp /etc/ganglia/gmond.conf $CHROOT/etc/ganglia/gmond.conf
cp: overwrite '$CHROOT/etc/ganglia/gmond.conf'? y
[root@centos-master ~]# echo "gridname MySite" >> /etc/ganglia/gmetad.conf
[root@centos-master ~]# systemctl enable gmond.service
Created symlink from /etc/systemd/system/multi-user.target.wants/gmond.service to /usr/lib/systemd/system/gmond.service.
[root@centos-master ~]# systemctl enable gmetad.service
Created symlink from /etc/systemd/system/multi-user.target.wants/gmetad.service to /usr/lib/systemd/system/gmetad.service.
[root@centos-master ~]# systemctl start gmond.service
[root@centos-master ~]# systemctl start gmetad.service
[root@centos-master ~]# chroot $CHROOT systemctl enable gmond.service
Created symlink /etc/systemd/system/multi-user.target.wants/gmond.service, pointing to /usr/lib/systemd/system/gmond.service.
[root@centos-master ~]# systemctl try-restart httpd.service
[root@centos-master ~]#
```
Install **clustershell**:
```
[root@centos-master ~]# yum -y install clustershell-ohpc
.
.
.
Complete!
[root@centos-master ~]# cd /etc/clustershell/groups.d
[root@centos-master groups.d]# mv local.cfg local.cfg.orig
[root@centos-master groups.d]# echo "adm: centos-master" > local.cfg
[root@centos-master groups.d]# echo "compute: netbooted[1-2]" >> local.cfg
[root@centos-master groups.d]# echo "all: @adm,@compute" >> local.cfg
[root@centos-master groups.d]# cat local.cfg
adm: centos-master
compute: netbooted[1-2]
all: @adm,@compute
[root@centos-master groups.d]# cd
[root@centos-master ~]#
```
Install **mrsh**:
```
[root@centos-master ~]# yum -y install mrsh-ohpc mrsh-rsh-compat-ohpc
.
.
.
Complete!
[root@centos-master ~]# yum -y --installroot=$CHROOT install mrsh-ohpc mrsh-rsh-compat-ohpc mrsh-server-ohpc
.
.
.
Complete!
[root@centos-master ~]# echo "mshell 21212/tcp # mrshd" >> /etc/services
[root@centos-master ~]# echo "mlogin 541/tcp # mrlogind" >> /etc/services
[root@centos-master ~]# chroot $CHROOT systemctl enable xinetd.service
[root@centos-master ~]#
```
Enable forwarding of system logs:
```
[root@centos-master ~]# perl -pi -e "s/\\#\\\$ModLoad imudp/\\\$ModLoad imudp/" /etc/rsyslog.conf
[root@centos-master ~]# perl -pi -e "s/\\#\\\$UDPServerRun 514/\\\$UDPServerRun 514/" /etc/rsyslog.conf
[root@centos-master ~]# systemctl restart rsyslog.service
[root@centos-master ~]# echo "*.* @192.168.0.1:514" >> $CHROOT/etc/rsyslog.conf
[root@centos-master ~]# perl -pi -e "s/^\*\.info/\\#\*\.info/" $CHROOT/etc/rsyslog.conf
[root@centos-master ~]# perl -pi -e "s/^authpriv/\\#authpriv/" $CHROOT/etc/rsyslog.conf
[root@centos-master ~]# perl -pi -e "s/^mail/\\#mail/" $CHROOT/etc/rsyslog.conf
[root@centos-master ~]# perl -pi -e "s/^cron/\\#cron/" $CHROOT/etc/rsyslog.conf
[root@centos-master ~]# perl -pi -e "s/^uucp/\\#uucp/" $CHROOT/etc/rsyslog.conf
[root@centos-master ~]#
```
Import files:
```
[root@centos-master ~]# wwsh file import /etc/passwd
[root@centos-master ~]# wwsh file import /etc/group
[root@centos-master ~]# wwsh file import /etc/shadow
[root@centos-master ~]# wwsh file import /etc/hosts
[root@centos-master ~]# wwsh file import /etc/slurm/slurm.conf
[root@centos-master ~]# wwsh file import /etc/munge/munge.key
[root@centos-master ~]#
```

Note: You may need to ignore errors:
```
ERROR:  Could not locate Warewulf's internal ldlinux.e32! Things might be broken!
ERROR:  Could not locate Warewulf's internal ldlinux.e64! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux64.efi! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux32.efi! Things might be broken!
```
Apparently, Warewulf is still pretty much x86-oriented.

### Assemble bootstrap image and VNFS (Virtual NFS) image

Edit _/etc/warewulf/bootstrap.conf_ file, add **virtio** drivers (and _modprobe_ them), also add 'drivers += updates/kernel/' at the end of the file, e.g.:
```
# List of drivers that should be included in the built initramfs. This could
# be a list of relative paths starting from /lib/modules/`uname -r`/, or
# specific driver names that you want to integrate.
drivers += kernel/drivers/net/, kernel/drivers/scsi/, kernel/drivers/ata/
drivers += kernel/drivers/message, kernel/drivers/md
drivers += kernel/drivers/block/, kernel/drivers/usb/host/
drivers += nfs, nfsd, nfs_common
drivers += fuse, ext2, ext3, ext4
drivers += ipmi_si, ipmi_devintf
 
# Infiniband drivers and Mellanox drivers
drivers += ib_ipath, ib_iser, ib_srpt, ib_sdp, ib_mthca, ib_qib, iw_cxgb3, cxgb3
drivers += iw_nes, mlx4_ib, ib_srp, ib_ipoib, ib_addr, rdma_cm, ib_ucm
drivers += ib_ucm, ib_uverbs, ib_umad, ib_cm, ib_mad, iw_cm, ib_core
drivers += rdma_ucm, ib_sa, mlx4_en, mlx4_core
drivers += rds, rds_rdma, rds_tcp, mlx4_vnic, mlx4_vnic_helper
drivers += ib_isert, xprtrdma
 
# Required for getting CPU frequency scaling to work right (SpeedStep/Turbo)
drivers += kernel/drivers/cpufreq/, kernel/arch/x86/kernel/cpu/cpufreq/
 
drivers += virtio, virtio_ring, virtio_mmio, virtio_scsi, virtio_net
 
# What Firmware images should be included in the bootstrap image.
firmware += 3com/*, acenic/*, bnx2*, cxgb3/*, e100/*, myricom/*, ti_*
firmware += tigon/*
 
# Modules that should be called directly by /sbin/modprobe (including
# options if any exist). Modules will be loaded in the order given, before
# automatic hardware detection.
modprobe += uhci-hcd, ohci-hcd, ehci-hcd, whci-hcd, isp116x-hcd, isp1362-hcd,
modprobe += xhci-hcd, sl811-hcd, sd_mod
# modprobe += mlx4_core log_num_mtts=20 log_mtts_per_seg=6, ib_srp
modprobe += virtio, virtio_ring, virtio_mmio, virtio_scsi, virtio_net
 
# OpenHPC additions for SLES12
drivers += af_packet, dns_resolver, auth_rpcgss, lockd, sunrpc
drivers += dm_mod, dcdbas, dell_rbu, ipmi_msghandler, shpchp, ehci_pci
drivers += wmi, processor, button, sg, igb, i2c_algo_bit, dca, ptp
drivers += pps_core, ahci, libahci, libata, scsi_mod
drivers += nfs_acl, nfsv3, nfsv4, coretemp
drivers += updates/kernel/
```
Assemble the image:
```
[root@centos-master ~]# wwbootstrap `uname -r`
Number of drivers included in bootstrap: 318
Number of firmware images included in bootstrap: 96
Building and compressing bootstrap
ERROR:  Could not locate Warewulf's internal ldlinux.e32! Things might be broken!
ERROR:  Could not locate Warewulf's internal ldlinux.e64! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux64.efi! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux32.efi! Things might be broken!
Integrating the Warewulf bootstrap: 4.5.0-23.el7.aarch64
Including capability: provision-adhoc
Including capability: provision-files
Including capability: provision-selinux
Including capability: provision-vnfs
Including capability: setup-filesystems
Including capability: transport-http
Compressing the initramfs
Locating the kernel object
Bootstrap image '4.5.0-23.el7.aarch64' is ready
Done.
[root@centos-master ~]#
```
Assemble VNFS image (this will take a lot of time!):
```
[root@centos-master ~]# wwvnfs --chroot $CHROOT
Using 'centos7.3' as the VNFS name
Creating VNFS image from centos7.3
Compiling hybridization link tree                           : 0.24 s
Building file list                                          : 0.86 s
Compiling and compressing VNFS                              : 150.56 s
Adding image to datastore                                   : ERROR:  Could not locate Warewulf's internal ldlinux.e32! Things might be broken!
ERROR:  Could not locate Warewulf's internal ldlinux.e64! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux64.efi! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux32.efi! Things might be broken!
277.69 s
Wrote a new configuration file at: /etc/warewulf/vnfs/centos7.3.conf
Total elapsed time                                          : 429.35 s
[root@centos-master ~]#
```

### Prepare bootloader image

Install bootloader package and copy bootloader image (_grubaa64.efi_) to _/tftpboot_:
```
[root@centos-master ~]# yum install grub2-efi
.
.
.
Complete!
[root@centos-master ~]# rpm -ql grub2-efi
/boot/efi/EFI/centos
/boot/efi/EFI/centos/fonts
/boot/efi/EFI/centos/fonts/unicode.pf2
/boot/efi/EFI/centos/gcdaa64.efi
/boot/efi/EFI/centos/grub.cfg
/boot/efi/EFI/centos/grubaa64.efi
/boot/efi/EFI/centos/grubenv
/boot/grub2/grubenv
/etc/grub2-efi.cfg
/usr/share/doc/grub2-efi-2.02
/usr/share/doc/grub2-efi-2.02/COPYING
[root@centos-master ~]# file /boot/efi/EFI/centos/grubaa64.efi
/boot/efi/EFI/centos/grubaa64.efi: PE32+ executable (EFI application) Unknown processor type 0xaa64 (stripped to external PDB), for MS Windows
[root@centos-master ~]# cp /boot/efi/EFI/centos/grubaa64.efi /tftpboot
[root@centos-master ~]# chmod 0644 /boot/efi/EFI/centos/grubaa64.efi
[root@centos-master ~]#
```
Create _/tftpboot/grub.cfg_ file with configuration for this image:
```
echo Now booting ${net_efinet0_hostname} with Warewulf bootstrap
echo Loading kernel...
linux (tftp)/warewulf/bootstrap/6/kernel ro wwhostname=$net_efinet0_hostname quiet wwmaster=$net_default_server wwnetdev=eth0
echo Done!
echo Loading initrd...
initrd (tftp)/warewulf/bootstrap/6/initfs.gz
echo Done!
boot
```
Edit _/etc/warewulf/dhcpd-template.conf_ file and change 'filename "/warewulf/lpxelinux.0";' to 'filename "grubaa64.efi";', e.g.:
```
.
.
.
# Ethernet Clients
} else {
    if option architecture-type = 00:09 {
        filename "/warewulf/syslinux64.efi";
    } elsif option architecture-type = 00:07 {
        filename "/warewulf/syslinux64.efi";
    } elsif option architecture-type = 00:06 {
        filename "/warewulf/syslinux32.efi";
    } else {
        filename "grubaa64.efi";
    }
}
.
.
.
```

### Register nodes for provisioning

Some preparations:
```
[root@centos-master ~]# echo "GATEWAYDEV=eth0" > /tmp/network.$$
[root@centos-master ~]# wwsh -y file import /tmp/network.$$ --name network
ERROR:  Could not locate Warewulf's internal ldlinux.e32! Things might be broken!
ERROR:  Could not locate Warewulf's internal ldlinux.e64! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux64.efi! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux32.efi! Things might be broken!
[root@centos-master ~]# wwsh -y file set network --path /etc/sysconfig/network --mode=0644 --uid=0
ERROR:  Could not locate Warewulf's internal ldlinux.e32! Things might be broken!
ERROR:  Could not locate Warewulf's internal ldlinux.e64! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux64.efi! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux32.efi! Things might be broken!
About to apply 3 action(s) to 1 file(s):
 
     SET: PATH                 = /etc/sysconfig/network
     SET: MODE                 = 0644
     SET: UID                  = 0
 
Proceed?
[root@centos-master ~]#
```
Register nodes:
```
[root@centos-master ~]# wwsh -y node new netbooted1 --ipaddr=192.168.0.101 --hwaddr=52:54:00:d4:6d:f6 -D eth0
ERROR:  Could not locate Warewulf's internal ldlinux.e32! Things might be broken!
ERROR:  Could not locate Warewulf's internal ldlinux.e64! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux64.efi! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux32.efi! Things might be broken!
[root@centos-master ~]# wwsh -y node new netbooted2 --ipaddr=192.168.0.102 --hwaddr=52:54:00:f8:85:84 -D eth0
ERROR:  Could not locate Warewulf's internal ldlinux.e32! Things might be broken!
ERROR:  Could not locate Warewulf's internal ldlinux.e64! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux64.efi! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux32.efi! Things might be broken!
[root@centos-master ~]# wwsh node list
ERROR:  Could not locate Warewulf's internal ldlinux.e32! Things might be broken!
ERROR:  Could not locate Warewulf's internal ldlinux.e64! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux64.efi! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux32.efi! Things might be broken!
NAME                GROUPS              IPADDR              HWADDR
================================================================================
netbooted1          UNDEF               192.168.0.101       52:54:00:d4:6d:f6
netbooted2          UNDEF               192.168.0.102       52:54:00:f8:85:84
[root@centos-master ~]#
```
Setup non-empty common kernel args for all the nodes (yes, they can't be empty), e.g.:
```
[root@centos-master ~]# wwsh -y provision set "netbooted*" --kargs "quiet"
ERROR:  Could not locate Warewulf's internal ldlinux.e32! Things might be broken!
ERROR:  Could not locate Warewulf's internal ldlinux.e64! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux64.efi! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux32.efi! Things might be broken!
[root@centos-master ~]#
```
Define provisioning image for hosts:
```
[root@centos-master ~]# wwsh -y provision set "netbooted*" --vnfs=centos7.3 --bootstrap=`uname -r` --files=passwd,group,shadow,slurm.conf,munge.key,network,hosts
ERROR:  Could not locate Warewulf's internal ldlinux.e32! Things might be broken!
ERROR:  Could not locate Warewulf's internal ldlinux.e64! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux64.efi! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux32.efi! Things might be broken!
[root@centos-master ~]#
```
Examine _/etc/dhcp/dhcpd.conf_ file, it should refer _grubaa64.efi_ and contain group of nodes defined:
```
.
.
.
# Ethernet Clients
} else {
    if option architecture-type = 00:09 {
        filename "/warewulf/syslinux64.efi";
    } elsif option architecture-type = 00:07 {
        filename "/warewulf/syslinux64.efi";
    } elsif option architecture-type = 00:06 {
        filename "/warewulf/syslinux32.efi";
    } else {
        filename "grubaa64.efi";
    }
}
.
.
.
group {
   # Evaluating Warewulf node: netbooted1 (DB ID:12)
   # Adding host entry for netbooted1-eth0
   host netbooted1-eth0 {
      option host-name netbooted1;
      hardware ethernet 52:54:00:d4:6d:f6;
      fixed-address 192.168.0.101;
      next-server 192.168.0.1;
   }
   # Evaluating Warewulf node: netbooted2 (DB ID:13)
   # Adding host entry for netbooted2-eth0
   host netbooted2-eth0 {
      option host-name netbooted2;
      hardware ethernet 52:54:00:f8:85:84;
      fixed-address 192.168.0.102;
      next-server 192.168.0.1;
   }
}
```
Also note that following lines should appear in _/etc/hosts_ file:
```
### ALL ENTRIES BELOW THIS LINE WILL BE OVERWRITTEN BY WAREWULF ###
#
# See provision.conf for configuration paramaters
 
 
# Node Entry for node: netbooted1 (ID=12)
192.168.0.101           netbooted1.localdomain netbooted1 netbooted1-eth0.localdomain netbooted1-eth0
 
# Node Entry for node: netbooted2 (ID=13)
192.168.0.102           netbooted2.localdomain netbooted2 netbooted2-eth0.localdomain netbooted2-eth0
```
Restart **DHCP server**:
```
[root@centos-master ~]# systemctl restart dhcpd.service
[root@centos-master ~]# systemctl status dhcpd.service
* dhcpd.service - DHCPv4 Server Daemon
   Loaded: loaded (/usr/lib/systemd/system/dhcpd.service; enabled; vendor preset: disabled)
   Active: active (running) since Thu 2017-05-25 22:22:07 BST; 1min 20s ago
     Docs: man:dhcpd(8)
           man:dhcpd.conf(5)
 Main PID: 2840 (dhcpd)
   Status: "Dispatching packets..."
   CGroup: /system.slice/dhcpd.service
           `-2840 /usr/sbin/dhcpd -f -cf /etc/dhcp/dhcpd.conf -user dhcpd -group dhcpd --no-pid
 
May 25 22:22:07 localhost.localdomain dhcpd[2840]: ** Ignoring requests on eth1.  If this is not what
May 25 22:22:07 localhost.localdomain dhcpd[2840]:    you want, please write a subnet declaration
May 25 22:22:07 localhost.localdomain dhcpd[2840]:    in your dhcpd.conf file for the network segment
May 25 22:22:07 localhost.localdomain dhcpd[2840]:    to which interface eth1 is attached. **
May 25 22:22:07 localhost.localdomain dhcpd[2840]:
May 25 22:22:07 localhost.localdomain dhcpd[2840]: Listening on LPF/eth0/52:54:00:be:ef:01/192.168.0.0/24
May 25 22:22:07 localhost.localdomain dhcpd[2840]: Sending on   LPF/eth0/52:54:00:be:ef:01/192.168.0.0/24
May 25 22:22:07 localhost.localdomain dhcpd[2840]: Sending on   Socket/fallback/fallback-net
May 25 22:22:07 localhost.localdomain systemd[1]: Started DHCPv4 Server Daemon.
May 25 22:22:07 localhost.localdomain dhcpd[2840]: data: hardware: raw packet not available
[root@centos-master ~]#
```
Verify that _/tftpboot/warewulf/bootstrap/6_ directory referenced in _/tftpboot/grub.cfg_ is now present:
```
[root@centos-master ~]# ls -la /tftpboot/warewulf/bootstrap/6
total 25344
drwxr-xr-x. 2 root root       51 May 25 08:31 .
drwxr-xr-x. 3 root root       15 Mar 30 00:04 ..
-rw-r--r--. 1 root root       32 May 25 08:31 cookie
-rw-r--r--. 1 root root 20520544 May 25 08:30 initfs.gz
-rw-r--r--. 1 root root  5426932 May 25 08:31 kernel
[root@centos-master ~]#
```

### Enable routing

Now let's make a gateway:
```
[root@centos-master ~]# iptables -t nat -A POSTROUTING -o eth1 -j MASQUERADE
[  923.098362] ip_tables: (C) 2000-2006 Netfilter Core Team
[  923.109002] nf_conntrack version 0.5.0 (16384 buckets, 65536 max)
 
[root@centos-master ~]# echo 1 > /proc/sys/net/ipv4/ip_forward
 
[root@centos-master ~]# iptables-save
# Generated by iptables-save v1.4.21 on Wed Feb 15 18:26:01 2017
*nat
:PREROUTING ACCEPT [0:0]
:INPUT ACCEPT [0:0]
:OUTPUT ACCEPT [0:0]
:POSTROUTING ACCEPT [0:0]
-A POSTROUTING -o eth1 -j MASQUERADE
COMMIT
# Completed on Wed Feb 15 18:26:01 2017
 
[root@centos-master ~]# cat /proc/sys/net/ipv4/ip_forward
1
[root@centos-master ~]#
```

## Start slave VMs (compute nodes)

In your _host machine_ use 'virsh start' command to start _netbooted1_ VM, then 'virsh console' to attach to its console:
```
# virsh start netbooted1
Domain netbooted1 started
 
# virsh console netbooted1
.
.
.
Now booting netbooted1 with Warewulf bootstrap
Loading kernel...
Done!
Loading initrd...
Done!
EFI stub: Booting Linux Kernel...
EFI stub: Using DTB from configuration table
EFI stub: Exiting boot services and installing virtual address map...
SetUefiImageMemoryAttributes - 0x000000013BE80000 - 0x0000000000040000 (0x0000000000000008)
SetUefiImageMemoryAttributes - 0x0000000138B10000 - 0x0000000000040000 (0x0000000000000008)
SetUefiImageMemoryAttributes - 0x0000000138A60000 - 0x0000000000050000 (0x0000000000000008)
SetUefiImageMemoryAttributes - 0x0000000138970000 - 0x0000000000040000 (0x0000000000000008)
SetUefiImageMemoryAttributes - 0x00000001388D0000 - 0x0000000000040000 (0x0000000000000008)
SetUefiImageMemoryAttributes - 0x0000000138830000 - 0x0000000000040000 (0x0000000000000008)
SetUefiImageMemoryAttributes - 0x0000000138790000 - 0x0000000000040000 (0x0000000000000008)
[    0.893112] kvm [1]: HYP mode not available
[    0.931268] Failed to find cpu0 device node
Now Booting Warewulf...
 
Setting the hostname (netbooted1):                                           OK
/init: line 47: can't create /proc/sys/kernel/hotplug: nonexistent directory
Loading drivers: uhci-hcd ohci-hcd ehci-hcd whci-hcd isp116x-hcd isp1362-hcd OKci-hcd sl811-hcd sd_mod virtio virtio_ring virtio_mmio virtio_scsi virtio_net
Detecting hardware:                                                          OK
Bringing up local loopback network:                                          OK
sh: ==: argument expected
Checking for network device: eth0 (eth0)                                     OK
Configuring eth0 via DHCP: (192.168.0.101/255.255.255.0)                     OK
Creating network initialization files: (eth0)Probing for HW Address: (52:54:0OK8a:6b:2c)
Starting syslogd:                                                            OK
Getting base node configuration:                                             OK
Starting the provision handler:
 * adhoc-pre                                                                 OK
 * filesystems                                                               OK
 * getvnfs Connecting to 192.168.0.1 (192.168.0.1:80)
 
vnfs-download        100% |*******************************|   237M  0:00:00 ETA
                                                                             OK
 * config                                                                    OK
 * runtimesupport                                                            OK
 * devtree                                                                   OK
 * kernelmodules                                                             OK
 * files                                                                     OK
 * mkbootable                                                           SKIPPED
 * adhoc-post                                                                OK
 * selinux                                                                   OK
 * umount                                                                    OK
 * postreboot                                                           SKIPPED
 
Stopping syslogd:                                                            OK
Calling /sbin/init in 3 seconds...
.
.
.
[  OK  ] Started Getty on tty1.
         Starting Getty on tty1...
[  OK  ] Started Serial Getty on ttyAMA0.
         Starting Serial Getty on ttyAMA0...
[  OK  ] Reached target Login Prompts.
 
CentOS Linux 7 (AltArch)
Kernel 4.5.0-23.el7.aarch64 on an aarch64
 
netbooted1 login: root
Password:
[root@netbooted1 ~]#
```

Note: Password for the 'root' user is the same as for your master VM administrator account.

Press _Ctrl+]_ to return to the host machine shell. Follow steps above in order to bring up the next compute node (_netbooted2_):
```
# virsh start netbooted2
Domain netbooted2 started
 
# virsh console netbooted2
.
.
.
CentOS Linux 7 (AltArch)
Kernel 4.5.0-23.el7.aarch64 on an aarch64
 
netbooted2 login: root
Password:
[root@netbooted2 ~]#
```
Press _Ctrl+]_ to return to the _host machine_ shell. Go back to the _master node_ VM and try to schedule 'uptime' command on slave VMs:
```
[root@centos-master ~]# pdsh -w netbooted[1-2] uptime
netbooted2: Warning: Permanently added 'netbooted2,192.168.0.102' (ECDSA) to the list of known hosts.
netbooted1: Warning: Permanently added 'netbooted1,192.168.0.101' (ECDSA) to the list of known hosts.
netbooted2:  08:10:19 up 14 min,  1 user,  load average: 0.00, 0.01, 0.03
netbooted1:  08:10:20 up 30 min,  1 user,  load average: 0.00, 0.01, 0.05
[root@centos-master ~]#
```
Response from slave VMs confirms that your single host cluster is ready to work.
It's worth to check whether _/etc/hosts_ on slave VMs contains IP addresses and host names of master node and all of the compute nodes:
```
[root@centos-master ~]# pdsh -w netbooted[1-2] cat /etc/hosts
netbooted2: 127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
netbooted2: ::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
netbooted2: 192.168.0.1 centos-master
netbooted2: ### ALL ENTRIES BELOW THIS LINE WILL BE OVERWRITTEN BY WAREWULF ###
netbooted2: #
netbooted2: # See provision.conf for configuration paramaters
netbooted2:
netbooted2:
netbooted2: # Node Entry for node: netbooted1 (ID=12)
netbooted2: 192.168.0.101           netbooted1.localdomain netbooted1 netbooted1-eth0.localdomain netbooted1-eth0
netbooted2:
netbooted2: # Node Entry for node: netbooted2 (ID=13)
netbooted2: 192.168.0.102           netbooted2.localdomain netbooted2 netbooted2-eth0.localdomain netbooted2-eth0
netbooted1: 127.0.0.1   localhost localhost.localdomain localhost4 localhost4.localdomain4
netbooted1: ::1         localhost localhost.localdomain localhost6 localhost6.localdomain6
netbooted1: 192.168.0.1 centos-master
netbooted1: ### ALL ENTRIES BELOW THIS LINE WILL BE OVERWRITTEN BY WAREWULF ###
netbooted1: #
netbooted1: # See provision.conf for configuration paramaters
netbooted1:
netbooted1:
netbooted1: # Node Entry for node: netbooted1 (ID=12)
netbooted1: 192.168.0.101           netbooted1.localdomain netbooted1 netbooted1-eth0.localdomain netbooted1-eth0
netbooted1:
netbooted1: # Node Entry for node: netbooted2 (ID=13)
netbooted1: 192.168.0.102           netbooted2.localdomain netbooted2 netbooted2-eth0.localdomain netbooted2-eth0
[root@centos-master ~]#
```
If not, the _/etc/hosts_ file must be resynced on all compute nodes:
```
[root@centos-master ~]# wwsh file resync hosts
ERROR:  Could not locate Warewulf's internal ldlinux.e32! Things might be broken!
ERROR:  Could not locate Warewulf's internal ldlinux.e64! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux64.efi! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux32.efi! Things might be broken!
[root@centos-master ~]# pdsh -w netbooted[1-2] /warewulf/bin/wwgetfiles
[root@centos-master ~]#
```

Note: There's a chance that you run 'wwgetfiles' command at the same time when synchronization is done on client nodes:
```
[root@centos-master ~]# pdsh -w netbooted[1-2] /warewulf/bin/wwgetfiles
netbooted1: ERROR: wwgetfiles already running
pdsh@centos-master: netbooted1: ssh exited with exit code 1
netbooted2: ERROR: wwgetfiles already running
pdsh@centos-master: netbooted2: ssh exited with exit code 1
[root@centos-master ~]#
```
Don't worry about that, just try again later (or even later than later).

Now 'pdsh -w netbooted[1-2] cat /etc/hosts' command should show proper content on all compute nodes.

Note: According to its name, 'virsh shutdown' does not shut down given VM. In order to shut it down, use 'virsh destroy' command on the host machine:
```
# virsh list --all
 Id    Name                           State
----------------------------------------------------
  1    centos-master                  running
  2    netbooted1                     running
  3    netbooted2                     running
 
# virsh destroy netbooted1
Domain netbooted1 destroyed
 
# virsh list --all
 Id    Name                           State
----------------------------------------------------
  1    centos-master                  running
 -     netbooted1                     shut off
  3    netbooted2                     running
 
#
```
Then you can use 'virsh start' command to start it again. Other useful command is 'virsh reset' which can be used to reboot the VM at any time.

## Testing SLURM

### Install required software on master node

In order to build example workload, we need compilers and MPI implementation (e.g. openmpi) in your _master node_:
```
[root@centos-master ~]# yum -y install gnu-compilers-ohpc
.
.
.
Complete!
[root@centos-master ~]# yum -y install openmpi-gnu-ohpc
.
.
.
Complete!
[root@centos-master ~]#
```

### Enable and start SLURM and munge services on master and compute nodes

In your _master node_ console type:
```
[root@centos-master ~]# systemctl enable munge.service
[root@centos-master ~]# systemctl enable slurmctld.service
Created symlink from /etc/systemd/system/multi-user.target.wants/slurmctld.service to /usr/lib/systemd/system/slurmctld.service.
[root@centos-master ~]# systemctl start munge.service
[root@centos-master ~]# systemctl start slurmctld.service
[root@centos-master ~]# pdsh -w netbooted[1-2] systemctl start slurmd.service
[root@centos-master ~]# pdsh -w netbooted[1-2] systemctl status slurmd.service
netbooted2: â slurmd.service - Slurm node daemon
netbooted2:    Loaded: loaded (/usr/lib/systemd/system/slurmd.service; disabled; vendor preset: disabled)
netbooted2:    Active: active (running) since Fri 2017-05-26 17:12:11 BST; 24s ago
netbooted2:   Process: 4222 ExecStart=/usr/sbin/slurmd $SLURMD_OPTIONS (code=exited, status=0/SUCCESS)
netbooted2:  Main PID: 4224 (slurmd)
netbooted2:    CGroup: /system.slice/slurmd.service
netbooted2:            ââ4224 /usr/sbin/slurmd
netbooted2:
netbooted2: May 26 17:12:01 netbooted2 systemd[1]: Starting Slurm node daemon...
netbooted2: May 26 17:12:11 netbooted2 systemd[1]: PID file /var/run/slurmd.pid not readable (yet?) after start.
netbooted2: May 26 17:12:11 netbooted2 systemd[1]: Started Slurm node daemon.
netbooted1: â slurmd.service - Slurm node daemon
netbooted1:    Loaded: loaded (/usr/lib/systemd/system/slurmd.service; disabled; vendor preset: disabled)
netbooted1:    Active: active (running) since Fri 2017-05-26 17:12:11 BST; 24s ago
netbooted1:   Process: 4366 ExecStart=/usr/sbin/slurmd $SLURMD_OPTIONS (code=exited, status=0/SUCCESS)
netbooted1:  Main PID: 4368 (slurmd)
netbooted1:    CGroup: /system.slice/slurmd.service
netbooted1:            ââ4368 /usr/sbin/slurmd
netbooted1:
netbooted1: May 26 17:12:01 netbooted1 systemd[1]: Starting Slurm node daemon...
netbooted1: May 26 17:12:11 netbooted1 systemd[1]: PID file /var/run/slurmd.pid not readable (yet?) after start.
netbooted1: May 26 17:12:11 netbooted1 systemd[1]: Started Slurm node daemon.
[root@centos-master ~]#
```

### Prepare and schedule the workload

Create user 'test' for whom the job should be scheduled (and propagate it across the compute nodes):
```
[root@centos-master ~]# useradd -m test
[root@centos-master ~]# wwsh file resync passwd shadow group
ERROR:  Could not locate Warewulf's internal ldlinux.e32! Things might be broken!
ERROR:  Could not locate Warewulf's internal ldlinux.e64! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux64.efi! Things might be broken!
ERROR:  Could not locate Warewulf's internal syslinux32.efi! Things might be broken!
[root@centos-master ~]# pdsh -w netbooted[1-2] /warewulf/bin/wwgetfiles
[root@centos-master ~]#
```

Note: Once again, there's a chance that you run 'wwgetfiles' command at the same time when synchronization is done on client nodes:
```
[root@centos-master ~]# pdsh -w netbooted[1-2] /warewulf/bin/wwgetfiles
netbooted1: ERROR: wwgetfiles already running
pdsh@centos-master: netbooted1: ssh exited with exit code 1
netbooted2: ERROR: wwgetfiles already running
pdsh@centos-master: netbooted2: ssh exited with exit code 1
[root@centos-master ~]#
```
Don't worry about that, just try again later (or even later than later).

As the user 'test', compile and schedule example workload:
```
[root@centos-master ~]# su - test
Configuring SSH for cluster access
[test@centos-master ~]$ cat /opt/ohpc/pub/examples/mpi/hello.c
#include "mpi.h"
#include <stdio.h>
#include <stdlib.h>
#include <unistd.h>
 
int main(int argc, char *argv[])
{
  int num_procs, num_local;
  char mach_name[MPI_MAX_PROCESSOR_NAME];
  int mach_len;
 
  MPI_Init (&argc,&argv);
  MPI_Comm_size (MPI_COMM_WORLD, &num_procs);
  MPI_Comm_rank (MPI_COMM_WORLD, &num_local);
  MPI_Get_processor_name(mach_name,&mach_len);
 
  MPI_Barrier(MPI_COMM_WORLD);
 
  if(num_local == 0)
      printf("\n Hello, world (%i procs total)\n",num_procs);
 
  MPI_Barrier(MPI_COMM_WORLD);
 
  printf("    --> Process # %3i of %3i is alive. -> %s\n",
   num_local,num_procs,mach_name);
 
  MPI_Finalize();
  return 0;
}
[test@centos-master ~]$ module load prun
[test@centos-master ~]$ module load gnu
[test@centos-master ~]$ module load openmpi
[test@centos-master ~]$ mpicc -O3 -o hello /opt/ohpc/pub/examples/mpi/hello.c
[test@centos-master ~]$ srun -n 4 -N 2 --pty /bin/bash
[test@netbooted1 ~]$ ls -1
hello
[test@netbooted1 ~]$ prun ./hello
[prun] Master compute host = netbooted1
[prun] Resource manager = slurm
[prun] Launch cmd = mpirun ./hello
 
 Hello, world (4 procs total)
    --> Process #   0 of   4 is alive. -> netbooted1
    --> Process #   1 of   4 is alive. -> netbooted1
    --> Process #   3 of   4 is alive. -> netbooted2
    --> Process #   2 of   4 is alive. -> netbooted2
[test@netbooted1 ~]$ exit
[test@centos-master ~]$ logout
[test@centos-master ~]#
```
The 'Hello world' test completed, our single host cluster is up and running.
