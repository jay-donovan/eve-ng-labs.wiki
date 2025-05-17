# Image setup
for this lab you will need to download the free pfsense [iso image
](https://www.pfsense.org/download/)

I will also be using windows 10, but any OS with a browser will work.

In this lab I am using a NAT network to connect the pfsense firewalls to the internet.

### setting up image
following the [guide](https://www.eve-ng.net/index.php/3380-2/) on the eve-ng website you can create the image required.

### Creating the lab
you need to add two pfsense firewalls to your lab, as per the guide above you need to set the console mode to VNC.
when creating the two new nodes make sure you select 3 ethernet ports as we will use one for the HA link.


<img src="https://github.com/jay-donovan/eve-ng-labs/blob/main/wiki-images/eve-ng-pfsense.png" height="500">

the final topology looks like this.

<img src="https://github.com/jay-donovan/eve-ng-labs/blob/main/wiki-images/eve-ng-pfsense-topology.png" height="300">

### initial config

<img width="550" alt="eve-ng-pfsense-interface-selection" src="https://github.com/user-attachments/assets/355bed8e-3eb6-4f11-86cc-9992cab85c0b" />

Selected vtnet0 as internet and vtnet1 as LAN, the other will be left as unassigned for now.

<img width="528" alt="Screenshot 2025-05-17 at 12 14 14 pm" src="https://github.com/user-attachments/assets/22a8277c-106e-40e2-b67d-48cbefb40280" />


set the password (this will need to be changed later)


Complete this on both firewalls.

On the windows PC we are going to disable an interface as both firewalls will default to 192.168.1.1 and the two interfaces with the same IP range will cause issues.

<img width="550" alt="Screenshot 2025-05-17 at 12 21 36 pm" src="https://github.com/user-attachments/assets/cfbd3ee4-9e9a-4157-883e-659919728cf4" />

Once the NIC is disabled you will need to navigate to 192.168.1.1 and start configuring it.

<img width="550" alt="Screenshot 2025-05-17 at 12 18 18 pm" src="https://github.com/user-attachments/assets/9d9f906e-d13c-4b9a-b8d8-b5645752da5e" />



