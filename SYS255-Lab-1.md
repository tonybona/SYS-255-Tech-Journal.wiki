In this lab I created a small network using vSphere a cloud computing platform. I used this network to establish
a firewall from Opensense a open source firewall it was connected to a WAN(10.0.17.118/24) and a LAN(10.0.5.2/24)
,I configured Opensense in command prompt and assigned the Ip interfaces. Then I used Opensese GUI to allow the network to go through the firewall and connect to the internet. I confirmed that fw01 and sks01 could both ping without error. I opened PowerShell and used it order to check functionality of the networks and that the host and account name were correct. I ran Tracert  in command prompt with a max of 3 hops to show packets routing from the LAN to the WAN.

Items to research 

**vSphere**
A cloud computing platform from VMware that encompasses four products. ESXi a Type-1 hypervisor that runs on the host computers for the virtual machines executing and allocating resources. ESxi comes in two forms Installable which can be put onto a hard drive like any other operating system and Embedded which runs as firmware on the host computer.
vCenter server is the products that runs and stops the virtual machines along with other management tasks.
vcenter Client allows you to access vCenter remotely and is what the user mostly interacts with. The Virtual Machine File System is what vSphere uses to allocate disk space for virtual machines.
https://www.dummies.com/programming/networking/what-is-vsphere/

**PowerShell**
A task automation and configuration management framework from Microsoft, consisting of a command-line shell and associated scripting. Power Shell is opensource, its available on GitHub, it is object oriented and has a transcript
history for easy copying from file to script. 
https://docs.microsoft.com/en-us/powershell/scripting/overview?view=powershell-6

**Opensense **
An open source firewall with a wide array of features and a focus on ease of use. Opensese has interfaces for
easy access and for in depth approaches to firewalls. Opensense makes literature and community knowledge in front anyone who comes to the site. Twenty two features are listed on Opensense's website
including a VPN, two factor Authentication and rest API. Users can either navigate Opensense with a more marketable GUI or with a command line interface. Open sense as open source product is reliant on its community to continue the project and one can make a twenty five hundred euro investment annually to support the project and be on the platinum partner list an advertisement board for those companies.
https://opnsense.org/   

