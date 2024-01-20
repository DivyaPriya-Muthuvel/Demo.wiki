## Build Alma Linux 8 virtual machine

### Windows 10/11  
If you have a host machine that runs Windows 10 or Windows 11 operating system, then you need to open Git Bash terminal in administrator mode to build Alma Linux 8 virtual machine.  Please use the below commands to effectively build and boot the virtual machine.
  

```  
 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux  

 # Boot AlmaLinux 8 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant up

 # SSH to AlmaLinux 8 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant ssh

 # Exit from AlmaLinux 8 VM.
 $ exit

 # Halt Linux AlmaLinux 8 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant halt
```  
### Linux Ubuntu & Mac
    If you have a host machine that runs Linux Ubuntu or Mac operating system, then you need to open the terminal to build Linux Ubuntu 18.04 virtual machine.  Please use the below commands to effectively build and boot the virtual machine.

# Switch to Linux starter-kit directory.
$ cd /opt/kickstart-linux

# Boot Linux Ubuntu 18.04 VM using Vagrant.
$ sudo VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant up

# SSH to Linux Ubuntu 18.04 VM using Vagrant.
$ sudo VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant ssh

# Exit from Linux Ubuntu 18.04 VM.
$ exit

# Halt Linux Ubuntu 18.04 VM using Vagrant.
$ sudo VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant halt



Manage Linux Ubuntu 18.04 virtual machine

Windows 10/11
    If you have a host machine that runs Windows 10 or Windows 11 operating system, then you need to open Git Bash terminal in administrator mode to manage Linux Ubuntu 18.04 virtual machine. Please use the below commands to effectively manage the virtual machine.

# Switch to Linux starter-kit directory.
$ cd /opt/kickstart-linux

# Boot Linux Ubuntu 18.04 VM using Vagrant.
$ VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant up

# Halt Linux Ubuntu 18.04 VM using Vagrant.
$ VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant halt

# SSH to Linux Ubuntu 18.04 VM using Vagrant.
$ VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant ssh

# Provision Linux Ubuntu 18.04 VM using Vagrant.
$ VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant provision

# Destroy Linux Ubuntu 18.04 VM using Vagrant.
$ VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant destroy

Linux Ubuntu & Mac
    If you have a host machine that runs Linux Ubuntu or Mac operating system, then you need to open the terminal to manage Linux Ubuntu 18.04 virtual machine. Please use the below commands to effectively manage the virtual machine.

# Switch to Linux starter-kit directory.
$ cd /opt/kickstart-linux

# Boot Linux Ubuntu 18.04 VM using Vagrant.
$ sudo VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant up

# Halt Linux Ubuntu 18.04 VM using Vagrant.
$ sudo VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant halt

# SSH to Linux Ubuntu 18.04 VM using Vagrant.
$ sudo VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant ssh

# Provision Linux Ubuntu 18.04 VM using Vagrant.
$ sudo VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant provision

# Destroy Linux Ubuntu 18.04 VM using Vagrant.
$ sudo VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant destroy