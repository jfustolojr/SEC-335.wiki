# Home Lab Setup
## Perform this initial setup before adding virtual machines:
1. Install Kali ISO to host device
2. Go to Edit>Virtual Network Editor - change NAT network to 192.168.229.0
3. Add networks 4-6 with 10.0.{network number}.0 and remove host connection and DHCP from all three.
## Kali Linux:
1. Create a new Virtual Machine
2. Select manual install for operating system (Linux -> Ubuntu 64 bit)
3. Give it 40GB of drive space, 4GB of memory, and create a CD/ROM with the kali ISO.
4. Start VM
5. Install with default settings except for clicking yes to the GRUB boot loader with /dev/sda. Be sure to use generic usernames and a strong, non-personal password.
6. Once you reach the installation complete screen, force a power off (not natural shutdown). This will be the base kali VM and all VMs you interact with will be clones. Remove the CD/ROM
7. Create a linked clone of the kali base.
8. Launch VM and ensure networking works. You are done.
## Vyos:
1. Create a new Virtual Machine
2. Select manual install for operating system (Linux -> Debian 10 x 64 bit)
3. Give it 8GB of drive space, 1GB of memory, and create a CD/ROM with the vyos ISO.
4. Add another network adapter (NAT network is fine)
5. Run vyos (live version). vyos:vyos is default login
6. Type install image to install OS. Follow defaults.
7. The next time you are asked to enter a password, use a strong, non personal password.
8. Restart the VM.
9. Login and enter the following:
    * configure
    * show interfaces (record these names)
    * delete interfaces (all ethernet intefaces)
    * commit
    * save
10. Power off the VM ('poweroff' while not in config) and remove the CD/ROM.
11. Snapshot and create a linked clone using the snapshot.
12. Boot the VM, login, and change one network adapter to be on vmnet 5.
13. Enter the following (you can use shortened versions of each command step and just hit tab to auto-complete):
    * configure
    * set interfaces ethernet eth0 description "Nat on VMNET8"
    * set interfaces ethernet eth0 address 192.168.229.10/24
    * set interfaces ethernet eth1 description "RANGE on VMNET5"
    * set interfaces ethernet eth1 address 10.0.5.2./24
    * set protocols static route 0.0.0.0/0 next-hop 192.168.229.2
    * set system name-server 192.168.229.2
    * commit
    * save
14. Type "exit" to exit configuration mode, use "show interfaces" to verify your work, and test networking (with ping).
## CentOS
1. Create a new Virtual Machine
2. Select manual install for operating system (Linux -> CentOS 6 x 64 bit)
3. Give it 20GB of drive space, 1GB of memory, change the network adapter to VMNET 5 and create a CD/ROM with the CentOS ISO.
4. Start VM
5. Skip start tests and install using defaults. Use all of the allocated space. Stop when you reach software installation.
6. Add a Web Server when selecting software and customize it now. Add development tools and server platform development.
7. Reboot the VM, login and add a new generic user. Add the user to the wheel group so they have administrative privileges. 
8. Edit file /etc/sysconfig/network-scripts/ifcfg-eth0 and remove the hardware address, change the ONBOOT to yes and delete the UUID.
9. Remove /etc/udev/rules.d/70-persistent-net.rules
10. Remove the CD/ROM, create a snapshot of the VM, and make a linked clone using the snapshot.
11. Test that networking and if it can communicate, you are done.