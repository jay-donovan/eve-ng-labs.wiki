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
