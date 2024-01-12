## Welcome!

This page is for guiding users to begin with the installations to built Virtual Machines (VM).

## Contents

1. Installation manual for VirtualBox (Windows, Linux, and macOS)
1. Installation manual for Vagrant (Windows, Linux, and macOS)
1. Installation manual for Git Bash (for only Windows) 

> [!Note]
For a hassle-free usage experience, it is advisable to make sure that your host machine meets at least the following minimum specifications.    
RAM: 8GB or higher   
Processor: Intel Core i5 or equivalent

## ⬇️  Installation manual for VirtualBox (Windows, Linux, and macOS)
In this section, we'll be discussing the following topics:
1. What is VirtualBox
1. Install VirtualBox on Ubuntu Linux 
1. Install VirtualBox on Windows
1. Install VirtualBox on MAC OS
#### What is VirtualBox 
***

* VirtualBox is a powerful and dependable virtualization platform that allows users to create and manage virtual machines with ease. 
* It operates seamlessly on popular operating systems such as Windows, Linux, and macOS, making it a versatile and reliable choice for virtualization requirements. 
* Being an open-source software, VirtualBox can be downloaded and used for free, making it an affordable solution for individuals and organizations looking to improve their virtual infrastructure. 
#### 💻  Install VirtualBox on Windows 
*******
Follow the below steps in the Windows 10 or Windows 11 operating system to install VirtualBox. 
  
  
  ☑️ Step 1: Download the latest [VirtualBox](https://download.virtualbox.org/virtualbox/6.1.36/VirtualBox-6.1.36-152435-Win.exe) installer.  
  ☑️ Step 2: Open the installer, proceed with Next and Finish prompts to install VirtualBox.  
  ☑️ Step 3: Skip to step 4 if you are not using Hyper-V. If you happen to be using a hypervisor like Hyper-V, it must be disabled. There are two methods to disable Hyper-V, and the steps are listed below for your reference.  

Method 1: Disable Hyper-V from UI.  
Open **_Control Panel_**   
Select **_Programs_**  
Select **_Programs and Features_**  
Select **_Turn Windows Features on or off_**  
Set **_Hyper-V: false_**

Method 2: Disable Hyper-V from PowerShell.  
```$ Disable-WindowsOptionalFeature -Online -FeatureName Microsoft-Hyper-V-All```. 
  
 
  ☑️ Step 4: Install the VirtualBox Extension Pack on Windows 10 or Windows 11 operating system. Download the [VirtualBox Extension Pack](https://download.virtualbox.org/virtualbox/6.1.36/Oracle_VM_VirtualBox_Extension_Pack-6.1.36a-152435.vbox-extpack) add-on.  
  ☑️ Step 5: Open the VirtualBox desktop management console. Navigate to the Extension menu in the top menu bar and install the VirtualBox Extension Pack. 
#### 💻 Install VirtualBox on Ubuntu Linux 
***

Follow the below steps in the terminal on the Ubuntu 18.04 desktop machine to install VirtualBox.

````
# Install required system packages.
$ sudo apt install gcc make perl vim

# Download VirtualBox.
$ wget https://download.virtualbox.org/virtualbox/7.0.4/virtualbox-7.0_7.0.4-154605~Ubuntu~bionic_amd64.deb -P ~/Downloads

# Install VirtualBox.
$ sudo apt install ~/Downloads/virtualbox-7.0_7.0.4-154605~Ubuntu~bionic_amd64.deb

# Check VirtualBox version.
$ virtualbox --help

# Add host-only network configuration for VirtualBox.
$ sudo vim /etc/vbox/networks.conf
* 0.0.0.0/0 ::/0
```` 
> [!NOTE]
If you need a reference for using Vim editor, visit this page. [How to use terminal-based text editors in Linux machine?](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-use-terminal-based-text-editors-in-linux-machine) 

#### 💻  Install VirtualBox on MAC OS 
*******  
Follow the below steps in the Mac operating system to install VirtualBox. 
  
  
  ☑️ Step 1: Download the latest [VirtualBox](https://download.virtualbox.org/virtualbox/7.0.6/VirtualBox-7.0.6_BETA4-155176-macOSArm64.dmg) installer.  
  ☑️ Step 2: Open the installer, proceed with Continue and Install prompts to install VirtualBox.  
  ☑️ Step 3: Open the terminal and run below command to add VirtualBox host-only network configuration.  
````  
# Add host-only network configuration for VirtualBox.
$ sudo mkdir /etc/vbox
$ sudo vim /etc/vbox/networks.conf
* 0.0.0.0/0 ::/0
```` 
> [!NOTE]
If you need a reference for using Vim editor, visit this page. [How to use terminal-based text editors in Linux machine?](https://sloopstash.zohodesk.com/portal/en/kb/articles/how-to-use-terminal-based-text-editors-in-linux-machine) 

  ☑️ Step 4: Install the VirtualBox Extension Pack on Mac operating system. Download the [VirtualBox Extension Pack](https://download.virtualbox.org/virtualbox/7.0.6/Oracle_VM_VirtualBox_Extension_Pack-7.0.6a-155176.vbox-extpack) add-on.  
  ☑️ Step 5: Open the VirtualBox desktop management console. Navigate to the Extension menu in the top menu bar and install the VirtualBox Extension Pack.    

  
  
**To Be Continued...**