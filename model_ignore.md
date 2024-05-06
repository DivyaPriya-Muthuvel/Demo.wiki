
https://github.com/Netflix/Hystrix/wiki/FAQ%20:%20General
https://github.com/google/guava/wiki/FunctionalExplained#predicates
https://github.com/snowplow/snowplow/wiki/1-General-parameters-for-the-Javascript-tracker-v1#212-setting-a-collector-endpoint-eg-for-the-clojure-collector-using-setcollector-url
https://github.com/guard/guard/wiki/Analysis-of-inotify-events-for-different-editors#rubymine-v324--v40eap-lucid-64

### [[Alma Linux 9|Alma Linux 9]]  
[[Alma Linux 9|Alma Linux 9]]  

:link: **Alma Linux 8**

* [ Alma Linux 8 ](https://github.com/sloopstash/kickstart-linux/wiki/Alma-Linux-8)  
  * [Rocky Linux 9](https://github.com/sloopstash/kickstart-linux/wiki/Rocky-Linux-9)        
* [Alma Linux 9](https://github.com/sloopstash/kickstart-linux/wiki/Alma-Linux-9)  
* [Amazon Linux 2](https://github.com/sloopstash/kickstart-linux/wiki/Amazon-Linux-2)  
* [Linux CentOS 7](https://github.com/sloopstash/kickstart-linux/wiki/Linux-CentOS-7) 
* [Linux Ubuntu 18.04](https://github.com/sloopstash/kickstart-linux/wiki/Linux-Ubuntu-18.04)  
* [Linux Ubuntu 22.04](https://github.com/sloopstash/kickstart-linux/wiki/Linux-Ubuntu-22.04)   
* [Rocky Linux 8](https://github.com/sloopstash/kickstart-linux/wiki/Rocky-Linux-8)  
* [Rocky Linux 9](https://github.com/sloopstash/kickstart-linux/wiki/Rocky-Linux-9)    


[[Rocky Linux 9|Rocky Linux 9]]

***


#### [Alma Linux 8](https://github.com/sloopstash/kickstart-linux/wiki/Alma-Linux-8)  
  * [Rocky Linux 9](https://github.com/sloopstash/kickstart-linux/wiki/Rocky-Linux-9)        
#### [Alma Linux 9](https://github.com/sloopstash/kickstart-linux/wiki/Alma-Linux-9)  
* [Amazon Linux 2](https://github.com/sloopstash/kickstart-linux/wiki/Amazon-Linux-2)  
* [Linux CentOS 7](https://github.com/sloopstash/kickstart-linux/wiki/Linux-CentOS-7) 
* [Linux Ubuntu 18.04](https://github.com/sloopstash/kickstart-linux/wiki/Linux-Ubuntu-18.04)  
* [Linux Ubuntu 22.04](https://github.com/sloopstash/kickstart-linux/wiki/Linux-Ubuntu-22.04)   
* [Rocky Linux 8](https://github.com/sloopstash/kickstart-linux/wiki/Rocky-Linux-8)  
* [Rocky Linux 9](https://github.com/sloopstash/kickstart-linux/wiki/Rocky-Linux-9)    


### [[Alma Linux 9|Alma Linux 9]]  
[[Alma Linux 9|Alma Linux 9]]  


* [Alma Linux 8](https://github.com/sloopstash/kickstart-linux/wiki/Alma-Linux-8)  
  * [Rocky Linux 9](https://github.com/sloopstash/kickstart-linux/wiki/Rocky-Linux-9)        
* [Alma Linux 9](https://github.com/sloopstash/kickstart-linux/wiki/Alma-Linux-9)  
* [Amazon Linux 2](https://github.com/sloopstash/kickstart-linux/wiki/Amazon-Linux-2)  
* [Linux CentOS 7](https://github.com/sloopstash/kickstart-linux/wiki/Linux-CentOS-7) 
* [Linux Ubuntu 18.04](https://github.com/sloopstash/kickstart-linux/wiki/Linux-Ubuntu-18.04)  
* [Linux Ubuntu 22.04](https://github.com/sloopstash/kickstart-linux/wiki/Linux-Ubuntu-22.04)   
* [Rocky Linux 8](https://github.com/sloopstash/kickstart-linux/wiki/Rocky-Linux-8)  
* [Rocky Linux 9](https://github.com/sloopstash/kickstart-linux/wiki/Rocky-Linux-9)    


[[Rocky Linux 9|Rocky Linux 9]]

***


#### [Alma Linux 8](https://github.com/sloopstash/kickstart-linux/wiki/Alma-Linux-8)  
  * [Rocky Linux 9](https://github.com/sloopstash/kickstart-linux/wiki/Rocky-Linux-9)        
#### [Alma Linux 9](https://github.com/sloopstash/kickstart-linux/wiki/Alma-Linux-9)  
* [Amazon Linux 2](https://github.com/sloopstash/kickstart-linux/wiki/Amazon-Linux-2)  
* [Linux CentOS 7](https://github.com/sloopstash/kickstart-linux/wiki/Linux-CentOS-7) 
* [Linux Ubuntu 18.04](https://github.com/sloopstash/kickstart-linux/wiki/Linux-Ubuntu-18.04)  
* [Linux Ubuntu 22.04](https://github.com/sloopstash/kickstart-linux/wiki/Linux-Ubuntu-22.04)   
* [Rocky Linux 8](https://github.com/sloopstash/kickstart-linux/wiki/Rocky-Linux-8)  
* [Rocky Linux 9](https://github.com/sloopstash/kickstart-linux/wiki/Rocky-Linux-9)    

## VirtualBox
Follow the instructions to build and manage Alma Linux 8 virtual machine using Vagrant and VirtualBox hypervisor software. 


### AMD64 server edition

##### Windows 10/11
Open Git Bash terminal in administrator mode and use the below commands to build and boot the Alma Linux 8 virtual machine effectively.
  
``` ruby 
 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux  

 # Boot Alma Linux 8 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant up

 # SSH to Alma Linux 8 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant ssh 

 # Provision Alma Linux 8 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant provision
 
 # Exit from Alma Linux 8 VM.
 $ exit

 # Halt Alma Linux 8 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant halt  

 # Destroy Alma Linux 8 VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant destroy

```  
  

##### Linux Ubuntu & Mac
Open the terminal and use the below commands to build and boot the Alma Linux 8 virtual machine effectively.

``` ruby 

 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux  

 # Boot Alma Linux 8 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant up

 # SSH to Alma Linux 8 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant ssh  

 # Provision Alma Linux 8 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant provision
 
 # Exit from Alma Linux 8 VM.
 $ exit

 # Halt Alma Linux 8 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant halt 

 # Destroy Alma Linux 8 VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/alma-linux-8/virtualbox/amd64/server vagrant destroy



```  

Follow the below instructions to build and manage virtual machines using Vagrant.

### Windows 10/11
Open Git Bash terminal in administrator mode and use the below commands to build and boot virtual machines effectively. 
> [!TIP] 
[Refer Environment variables input options](https://github.com/sloopstash/kickstart-linux/wiki/Managing-virtual-machines-using-Vagrant#Guidance-to-set-environment-variables)
  
``` ruby 
 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux

 # Set Environment variables.
 $ export OS_NAME=$value
 $ export HYPERVISOR=$value
 $ export ARCHITECTURE=$value
 $ export OS_EDITION=$value
 
 # Sample Environment variables. For further reference navigate to 
 Guidance to set Environment variables section at the bottom. 

 $ export OS_NAME=ubuntu-linux-22-04
 $ export HYPERVISOR=virtualbox
 $ export ARCHITECTURE=amd64
 $ export OS_EDITION=server

 # Boot VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$ARCHITECTURE/$OS_EDITION vagrant up

 # SSH to VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$ARCHITECTURE/$OS_EDITION vagrant ssh 

 # Provision VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$ARCHITECTURE/$OS_EDITION vagrant provision
 
 # Exit from VM.
 $ exit

 # Halt VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$ARCHITECTURE/$OS_EDITION vagrant halt  

 # Destroy VM using Vagrant.
 $ VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$ARCHITECTURE/$OS_EDITION vagrant destroy

```  
 
### Linux Ubuntu & Mac
Open the terminal and use the below commands to build and boot virtual machine effectively. 
> [!TIP]
[Refer Environment variables input options.](https://github.com/sloopstash/kickstart-linux/wiki/Managing-virtual-machines-using-Vagrant#Guidance-to-set-environment-variables)

``` ruby 

 # Switch to Linux starter-kit directory.
 $ cd /opt/kickstart-linux  

 # Set Environment variables.
 $ export OS_NAME=$value
 $ export HYPERVISOR=$value
 $ export ARCHITECTURE=$value
 $ export OS_EDITION=$value

 # Sample Environment variables. For further reference navigate to 
 Guidance to set Environment variables section at the bottom. 

 $ export OS_NAME=ubuntu-linux-22-04
 $ export HYPERVISOR=virtualbox
 $ export ARCHITECTURE=amd64
 $ export OS_EDITION=server

 # Boot VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$ARCHITECTURE/$OS_EDITION vagrant up

 # SSH to VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$ARCHITECTURE/$OS_EDITION vagrant ssh  

 # Provision VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$ARCHITECTURE/$OS_EDITION vagrant provision
 
 # Exit from VM.
 $ exit

 # Halt VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$ARCHITECTURE/$OS_EDITION vagrant halt 

 # Destroy VM using Vagrant.
 $ sudo VAGRANT_CWD=./vagrant/$OS_NAME/$HYPERVISOR/$ARCHITECTURE/$OS_EDITION vagrant destroy 

```  
### Guidance to set Environment variables

Set the environment variables based on the required OS distribution, OS edition and available hypervisor based on your system architecture. 
> [!TIP]
To get the detailed idea on the OS distributions list check [kickstart-linux](https://github.com/sloopstash/kickstart-linux/tree/master/vagrant) repository.

``` python 

OS_name expected values:  
* alma-linux-8 
* alma-linux-9 
* amazon-linux-2 
* centos-linux-7
* rocky-linux-8
* rocky-linux-9
* ubuntu-linux-18-04
* ubuntu-linux-22-04  

Hypervisor expected values: 
* virtualbox
* vmware  

Architecture expected values: 
* amd64
* arm64  

OS_edition expected values: 
* server
* desktop  
``` 

