Follow the instructions to build and manage Linux Ubuntu 18.04 virtual machine.  

## Prerequisites  
- [Home](https://github.com/DivyaPriya-Muthuvel/Demo/wiki)
  

## Windows 10/11  
Open Git Bash terminal in administrator mode and use the below commands to build and boot the Linux Ubuntu 18.04 virtual machine effectively.
  
```  

 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux  

 # Boot Linux Ubuntu 18.04 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant up

 # SSH to Linux Ubuntu 18.04 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant ssh 

 # Provision Linux Ubuntu 18.04 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant provision
 
 # Exit from Linux Ubuntu 18.04 VM.
 $ exit

 # Halt Linux Ubuntu 18.04 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant halt  

 # Destroy Linux Ubuntu 18.04 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant destroy

```  
  

## Linux Ubuntu & Mac 
  
Open the terminal and use the below commands to build and boot the Linux Ubuntu 18.04 virtual machine effectively.

```  

 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux  

 # Boot Linux Ubuntu 18.04 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant up

 # SSH to Linux Ubuntu 18.04 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant ssh  

 # Provision Linux Ubuntu 18.04 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant provision
 
 # Exit from Linux Ubuntu 18.04 VM.
 $ exit

 # Halt Linux Ubuntu 18.04 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant halt 

 # Destroy Linux Ubuntu 18.04 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/ubuntu-18-04/virtualbox/amd64/server vagrant destroy

```  
    

## Additional Resources  
* [AlmaLinux 8](https://github.com/DivyaPriya-Muthuvel/Demo/wiki/AlmaLinux-8)  
* [AlmaLinux 9](https://github.com/DivyaPriya-Muthuvel/Demo/wiki/AlmaLinux-9)  
* [Amazon Linux 2](https://github.com/DivyaPriya-Muthuvel/Demo/wiki/Amazon-Linux-2)  
* [Centos 7](https://github.com/DivyaPriya-Muthuvel/Demo/wiki/CentOS-7)  
* [Rocky Linux 8](https://github.com/DivyaPriya-Muthuvel/Demo/wiki/Rocky-Linux-8)  
* [Rocky Linux 9](https://github.com/DivyaPriya-Muthuvel/Demo/wiki/Rocky-Linux-9)    
* [Ubuntu 18-04](https://github.com/DivyaPriya-Muthuvel/Demo/wiki/Ubuntu-18.04)  
* [Ubuntu 22-04](https://github.com/DivyaPriya-Muthuvel/Demo/wiki/Ubuntu-22.04)  
* FAQ  
* [Issues/Clarifications](https://github.com/sloopstash/kickstart-linux/issues)  
* [Knowledge Base](https://sloopstash.zohodesk.com/portal/en/kb)  
* [LinkedIn](https://www.linkedin.com/company/sloopstash/)

