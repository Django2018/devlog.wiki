* 1 set up VMware Fusion(ver professional8.5.1 4543325) in my MAC.
* 2 download a CentOS 7 iso from net (CentOS-7-x86_64-DVD-1810.iso)
* 3 add virtual in the VMware Fusion from the iso and begin to setup CentOS7
* 4 beware of not using mini mode
* 5 reinstall VMware Tools and unpack the VMwareTools-10.0.10-4301679.tar.gz
* cd /vmware-tools-distribwm
* su root
* ./vmware-install.pl 
* all choices should be YES/ENTER
* maybe need the follows:
* sudo yum install gcc
* sudo yum install kernel-devel
* sudo yum install fuse

* now we can configure the share folder in the VMware Fusion, but we can find nothing in /mnt/hgfs.
* 6 I execute command vmware-hgfsclient and find the share folder name "GitHub"
* 7 try to execute "mount  -t vmhgfs .host:/ /mnt/hgfs" and find "Error: cannot mount filesystem: No such device"
*  so the follows are needed:
*  yum install open-vm-tools   (you should always execute it when you reboot OS)
*  vmhgfs-fuse .host:/ /mnt/hgfs
* now I can see the shared folder in /mnt/hgfs/, but I must visit the shared folder with user root.
* That's not OK . so:
* vmhgfs-fuse .host:/ /mnt/hgfs -o nonempty -o allow_other
* now the non-root user can visit it.
 