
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


