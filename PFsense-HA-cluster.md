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
<img src="https://github.com/jay-donovan/eve-ng-labs/blob/main/wiki-images/pfsense-ha/eve-ng-pfsense-interface-selection.png" height="300">

<img width="550" alt="eve-ng-pfsense-interface-selection" src="https://github.com/user-attachments/assets/355bed8e-3eb6-4f11-86cc-9992cab85c0b" />
