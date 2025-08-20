# Windows Server 2022 Failover Cluster
In this lab we are going to create a failover cluster from scratch. Because we are running this lab in EVE-NG we are going to use a Windows Server as our SAN.

## EVE-NG Topology
* 4 X L2 Switches
* 1 X PFSense Firewall
* 1 X Windows Server 2022 | two drives 1x 60GB 1x 500GB
* 2 X Windows Server 2022 Core 
* 1 X Windows 10 PC

<img width="553" height="570" alt="Screenshot 2025-08-19 at 5 45 24 pm" src="https://github.com/user-attachments/assets/63933e94-bd10-4804-bf69-2232f9cf7c65" />
 

## IP Ranges
| Purpose  | VLAN ID | IP/Mask| Gateway |
| ------------- | ------------- | ------------- | ------------- |
| iSCSI Fault Domain 1  | 110  | 192.168.110.0/24  | N/A  |
| iSCSI Fault Domain 2  | 111  | 192.168.111.0/24  | N/A  |
| Cluster Management  | 112  | 192.168.112.0/24  | 192.168.112.1  |
| Live Migration  | 113  | 192.168.113.0/24  | N/A |

## Pfsense firewall initial configuration
ensure VNC is selected in the eve-ng device settings
<img width="400" height="56" alt="Screenshot 2025-08-20 at 2 02 38 pm" src="https://github.com/user-attachments/assets/ec052155-bef8-4dd7-892c-b53c0bba2fc0" />

Turn on the firewall and open up the console.
you may need to press enter to get it to prompt for you to select which interface is LAN and which is WAN. In our setup e0 (label in eve-ng) is WAN e1 is LAN to pfSense vtnet0 is WAN vtnet1 is LAN
<img width="387" height="169" alt="Screenshot 2025-08-20 at 2 06 09 pm" src="https://github.com/user-attachments/assets/df23dcfb-c3a3-4c8d-9ade-4f80bd65b417" />

Select y and press enter to reboot.

<img width="314" height="61" alt="Screenshot 2025-08-20 at 2 08 53 pm" src="https://github.com/user-attachments/assets/33f8d203-806a-49dc-841f-c079470f6ff7" />

Set a password (entering it twice) on the firewall and press enter. The firewall should now provide internet access to the lab.


## Windows Core Server Setup
**Starter Tip** for Windows Server OS you need to press control-alt-delete in eve-ng select contol-alt-shift select "On-screen keyboard"

<img width="531" height="169" alt="Screenshot 2025-08-20 at 2 13 55 pm" src="https://github.com/user-attachments/assets/db6413a7-e750-4664-9220-09e46cfde25c" />


select on the virtual keyboard ctl-alt-delete

<img width="531" height="169" alt="Screenshot 2025-08-20 at 2 14 14 pm" src="https://github.com/user-attachments/assets/fd179a4d-a2fd-4b95-afbb-cd6e4fb2641d" />

Install the OS on the Windows Core Servers, select a password, login with steps above, complete windows updates to complete this select option 6 in sconfig, and select all, you may have to do than once.

Next we will install Application Compatibility Features on demand, this will give us access to tools like:
* mmc.exe
* Disk Manager
* Event Viewer
* File Explore
* Hyper-v manager
* and many more

from sconfig select 15 to exit to powershell and enter this command

`Add-WindowsCapability -Online -Name "ServerCore.AppCompatibility~~~~0.0.1.0"`

reboot, login and exit sconfig by typing 15 and try opening explorer.exe

<img width="531" height="403" alt="Screenshot 2025-08-20 at 2 19 46 pm" src="https://github.com/user-attachments/assets/9f330455-b8de-44ec-b1db-90bbffd30915" />

this can now be closed, next we will start identifying and naming network adapters. In powershell type:

`ncpa.cpl`

this will open the network adapters, next in eve-ng we will start disconnecting network adapters and see which ones go offline, this is the same as if you where unplugging cables plugged into your physical server to see what turns off.

right click on a cable plugged into the server and select "Suspend Link"

<img width="113" height="94" alt="Screenshot 2025-08-20 at 2 24 23 pm" src="https://github.com/user-attachments/assets/1b535527-7512-4f54-b075-674d563ad82f" />

you now should see the link have two red dots in the eve-ng display and also see it disconnected in network connections

<img width="502" height="430" alt="Screenshot 2025-08-20 at 2 25 08 pm" src="https://github.com/user-attachments/assets/9734ff8d-85a5-4b31-a10c-e14636c85454" />

We now can rename this adapter (right click select rename) in my case the naming convention is going to be:
* SAN-1 (connected to STORAGE-SWITCH-1)
* SAN-2 (connected to STORAGE-SWITCH-2)
* LAN-1 (connected to SWITCH-1)
* LAN-2 (connected to SWITCH-2)

We can also start setting static addresses for the SAN-1 and SAN-2 NICs.

### Windows Hosts IP Address Table (SAN)
| IP  | MASK | GATEWAY | NIC | HOST |
| ------------- | ------------- | ------------- | ------------- |  ------------- |
| 192.168.110.10  | 255.255.255.0  | N/A  | SAN-1  | HOST-1 |
| 192.168.111.10  | 255.255.255.0  | N/A  | SAN-2  | HOST-1 |
| 192.168.110.11  | 255.255.255.0  | N/A  | SAN-1  | HOST-2 |
| 192.168.111.11  | 255.255.255.0  | N/A  | SAN-2  | HOST-2 |

We now need to install MPIO (multipathing to storage)

`Install-WindowsFeature -Name Multipath-IO`

after the install open the configuration tool:
`mpiocpl.exe`

<img width="524" height="252" alt="Screenshot 2025-08-20 at 2 55 41 pm" src="https://github.com/user-attachments/assets/a715af59-3892-431f-afa8-0769aefc6182" />

Go to Tab discover Multi-Paths, ticket add support for iSCSI devices and click add, press ok, press ok.

now we need to point the windows servers at the SAN and start the iSCSI service for this we will use powershell.

setting the service to start automatically on boot and starting it manually now

`Set-Service -Name MSiSCSI -StartupType Automatic`

`Start-Service -Name MSiSCSI`

### Windows Hosts IP Address Table (SAN) continued
| IP  | MASK | GATEWAY | NIC | HOST |
| ------------- | ------------- | ------------- | ------------- |  ------------- |
| 192.168.110.10  | 255.255.255.0  | N/A  | SAN-1  | HOST-1 |
| 192.168.111.10  | 255.255.255.0  | N/A  | SAN-2  | HOST-1 |
| 192.168.110.11  | 255.255.255.0  | N/A  | SAN-1  | HOST-2 |
| 192.168.111.11  | 255.255.255.0  | N/A  | SAN-2  | HOST-2 |
| 192.168.110.110  | 255.255.255.0  | N/A  | SAN-SW-1-1  | SAN |
| 192.168.110.111  | 255.255.255.0  | N/A  | SAN-SW-1-2  | SAN |
| 192.168.111.110  | 255.255.255.0  | N/A  | SAN-SW-2-1  | SAN |
| 192.168.111.111  | 255.255.255.0  | N/A  | SAN-SW-2-2  | SAN |

### Setting up the SAN / Windows Storage Server
SANs have many different brands, in this case we are going to use a windows server and treat it like a SAN. Install you OS, create your user, login.

Open Server Manager > Manage > Add Roles and Features

Under Server roles select
* iSCSI Target Server
* iSCSI Target Storage Provider (VDS and VSS hardware providers)

<img width="774" height="550" alt="Screenshot 2025-08-20 at 6 52 01 pm" src="https://github.com/user-attachments/assets/10bec288-8b58-4218-8773-f51b5a14dcd1" />

Then continue on and install the Roles

Using the same methods above suspending links identify your network adapters on the server and set static IPs.

In the naming sequence above SAN-SW-2-1 is the network adapter connected to Storage Switch 2 (e2 port on the server) its IP is set to 192.168.111.110

<img width="469" height="340" alt="Screenshot 2025-08-20 at 7 02 06 pm" src="https://github.com/user-attachments/assets/200d3526-b0e6-4b23-81a9-5821fd16c303" />

Now the IP addresses are setup on the SAN we can now point the HOST servers towards their storage.

In powershell on Host 1 we will use the following commands

`# Host-1 NICs`

`$InitiatorIP1 = "192.168.110.10"`

`$InitiatorIP2 = "192.168.111.10"`


`# SAN portals`

`$Portal1 = "192.168.110.110"`

`$Portal2 = "192.168.110.111"`

`$Portal3 = "192.168.111.110"`

`$Portal4 = "192.168.111.111"`


`# Add portals`

`New-IscsiTargetPortal -TargetPortalAddress $Portal1 -ErrorAction SilentlyContinue`

`New-IscsiTargetPortal -TargetPortalAddress $Portal2 -ErrorAction SilentlyContinue`

`New-IscsiTargetPortal -TargetPortalAddress $Portal3 -ErrorAction SilentlyContinue`

`New-IscsiTargetPortal -TargetPortalAddress $Portal4 -ErrorAction SilentlyContinue`


`# Connect InitiatorIP1 to Portal1+2`

`Get-IscsiTarget | Where-Object TargetPortalAddress -eq $Portal1 | ForEach-Object { Connect-IscsiTarget -NodeAddress $_.NodeAddress -IsPersistent $true -IsMultipathEnabled $true -InitiatorPortalAddress $InitiatorIP1 -TargetPortalAddress $Portal1 -ErrorAction SilentlyContinue }`

`Get-IscsiTarget | Where-Object TargetPortalAddress -eq $Portal2 | ForEach-Object { Connect-IscsiTarget -NodeAddress $_.NodeAddress -IsPersistent $true -IsMultipathEnabled $true -InitiatorPortalAddress $InitiatorIP1 -TargetPortalAddress $Portal2 -ErrorAction SilentlyContinue }`

`# Connect InitiatorIP2 to Portal3+4`
`Get-IscsiTarget | Where-Object TargetPortalAddress -eq $Portal3 | ForEach-Object { Connect-IscsiTarget -NodeAddress $_.NodeAddress -IsPersistent $true -IsMultipathEnabled $true -InitiatorPortalAddress $InitiatorIP2 -TargetPortalAddress $Portal3 -ErrorAction SilentlyContinue }`

`Get-IscsiTarget | Where-Object TargetPortalAddress -eq $Portal4 | ForEach-Object { Connect-IscsiTarget -NodeAddress $_.NodeAddress -IsPersistent $true -IsMultipathEnabled $true -InitiatorPortalAddress $InitiatorIP2 -TargetPortalAddress $Portal4 -ErrorAction SilentlyContinue }`

<img width="763" height="126" alt="Screenshot 2025-08-20 at 7 34 39 pm" src="https://github.com/user-attachments/assets/1974fe71-7353-40d3-ad92-79193f88c08c" />
<img width="758" height="338" alt="Screenshot 2025-08-20 at 8 23 23 pm" src="https://github.com/user-attachments/assets/a5161020-8819-4419-b5c3
<img width="758" height="150" alt="Screenshot 2025-08-20 at 8 23 40 pm" src="https://github.com/user-attachments/assets/55b4b147-24ff-4911-b5fe-998f7bedfb88" />
-d78684aec9b5" />
<img width="758" height="150" alt="Screenshot 2025-08-20 at 8 23 52 pm" src="https://github.com/user-attachments/assets/255d1644-6efa-4f72-be76-f57d0d7cda67" />

<img width="763" height="168" alt="Screenshot 2025-08-20 at 7 34 19 pm" src="https://github.com/user-attachments/assets/529906f5-7151-4324-a6e7-2febe2fa37e7" />

Complete the same setups on Host-2 with the Host-2 IP addresses 

`# Host-2 NICs`

`$InitiatorIP1 = "192.168.110.11"`

`$InitiatorIP2 = "192.168.111.11"`

## Final Setup of SAN
Now the hosts are pointing at the SAN we need to create volumes and map them.

Login to the SAN and open server manager select File and Storage Services > iSCSI > to create an iSCSI virtual disk, start the New iSCSI Virtual Disk Wizard

<img width="701" height="279" alt="Screenshot 2025-08-20 at 7 55 15 pm" src="https://github.com/user-attachments/assets/c65d3596-ca1c-456a-8dea-5558902c3b36" />

Select type a custom path and select your 500GB disk.
Name the Virtual Disk - I called mine SAN-1, Select the size, I selected 150GB and dynamically expanding, Select New iSCSI target, Name the target, I called mine HOSTS, Click Add, Select the cache on the target server


`# Claim all iSCSI devices for MPIO`

`Start-Process -FilePath "mpclaim.exe" -ArgumentList "-r -i -d 9" -Verb RunAs -Wait`


