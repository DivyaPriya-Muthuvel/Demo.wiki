# AlmaLinux 8  
  
AlmaLinux is a community-owned, stable, sustainable, and freely available Linux distribution focused on long-term compatibility with Red Hat Enterprise Linux (RHEL). It is developed and maintained by the non-profit AlmaLinux OS Foundation and powered by the community through public bug reports, testing, and contributions. AlmaLinux provides a drop-in replacement for RHEL deployments without paid RHEL subscriptions. It is a 1:1 binary compatible with RHEL, allowing easy migration of workloads. AlmaLinux adheres to RHEL release cycles and schedules for a predictable roadmap. With community-driven development, it aims to provide a solid, open-source alternative to paid RHEL subscriptions for individuals and organizations running production environments.  

## Prerequisites to build AlmaLinux 8 VM

[Check this page before proceeding further](https://github.com/DivyaPriya-Muthuvel/Demo/wiki/Getting-Started-Sample) 

## Deploy AlmaLinux 8 Virtual Machine on Windows 
Open Git Bash terminal in administrator mode and do the following:

 Switch to Linux starter-kit directory  
`$ cd /opt/kickstart-linux`

To boot Linux AlmaLinux 8 VM using Vagrant  
`$ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant up`  

To SSH to Linux AlmaLinux 8 VM using Vagrant  
`$ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant ssh`

To provision Linux AlmaLinux 8 VM using Vagrant  
`$ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant provision`  

To halt Linux AlmaLinux 8 VM using Vagrant  
`$ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant halt`

To destroy Linux AlmaLinux 8 VM using Vagrant  
`$ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant destroy` 
  
 
## Linux Ubuntu & Mac  
To begin, launch a terminal session and follow these instructions:

Switch to Linux starter-kit directory  
`$ cd /opt/kickstart-linux`

To boot Linux AlmaLinux 8 VM using Vagrant  
`$ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant up`  
  
To SSH to Linux AlmaLinux 8 VM using Vagrant  
`$ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant ssh`  
  
To provision Linux AlmaLinux 8 VM using Vagrant  
`$ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant provision`

To halt Linux AlmaLinux 8 VM using Vagrant  
`$ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant halt`

To destroy Linux AlmaLinux 8 VM using Vagrant  
`$ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant destroy`  
  
## Useful links with tips & tricks
FAQ  
For further clarifications and queries reach us at, [Issues.](https://github.com/sloopstash/kickstart-linux/issues) 

## Moving Forward
Resources are available for below VM's. You can also pick the one that better fits your needs and build your VM.

Alma Linux 8  
Alma Linux 9  
Amazon Linux 2  
Centos 7  
Rocky Linux 8  
Rocky Linux 9  
Ubuntu 18-04  
Ubuntu 22-04 

**SloopStash**
[Knowledge Base](https://sloopstash.zohodesk.com/portal/en/kb) | [Community](https://sloopstash.zohodesk.com/portal/en/community/recent) | [LinkedIn](https://www.linkedin.com/company/sloopstash/)
