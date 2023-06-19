# Welcome to the AzureStackHCI Deployment and In-Place Upgrade Guide

## Upgrading using an ISO file.

Before Upgrading the Azure Stack HCI OS to a newer version manually using the ISO method, it is recommended to upgrade the Azure Stack HCI Cluster Nodes using conventional upgrade methods such as Windows Admin Center or Cluster Aware Updating which will orchestrate the upgrade of each cluster node seamlessly and will allow for the latest image to be downloaded from the Microsoft Update Servers on the internet.

**Note:** Feature updates i.e. the OS version updates are not currently supported through WSUS and hence for any disconnected Azure Stack HCI Environments a manual upgrade using an ISO will be employed.

### Before you begin
1. Download the latest Azure Stack HCI ISO from: [Download Azure Stack HCI Operating System ISO](https://azure.microsoft.com/products/azure-stack/hci/hci-download/)
2. Ensure each cluster node is at the same Quality Update i.e. monthly update level.
3. All the cluster nodes must be installed with latest Hardware Updates i.e. BIOS \ Firmware and Drivers.

### Starting the In-Place Upgrade
1. Pause or Suspend and Drain the Cluster Node you are going to upgrade using the PowerShell command: -

      `Suspend-ClusterNode -Name Node1 -Drain -Wait`

2. Attach the ISO to the cluster node using the OEMs Lights-Out Management interface such as iLO (HP), iDRAC (Dell), BMC (Lenovo) etc.
3. While logged on to the node using the Lights-Out Management interface change directory to the CD\DVD mounting the ISO file.
4. Run the command shown below to start the Setup which will Auto Upgrade the OS and dump log files under C:\Temp\IPU for review should the upgrade fail.

      `.\setup.exe /Auto Upgrade /CopyLogs C:\Temp\IPU`

5. The setup will start, and you can see the progress on the screen as shown below: -

![image](https://user-images.githubusercontent.com/44971599/189939975-6dfccd28-dfe3-4ff8-9350-266b0ed03022.png)

![image](https://user-images.githubusercontent.com/44971599/189940008-abdb764c-6540-4035-9ab9-eea7f2976654.png)

6. The Node will reboot and show the screen as shown below.

![image](https://user-images.githubusercontent.com/44971599/189941786-31d373a1-d658-42b0-9e12-53da89b1cf11.png)

7. Once it has finished upgrading the OS you will see the login window. You may login and confirm the version by running the command: -

      `Get-ComputerInfo | Select OSDisplayVersion`

8. Resume \ Un-Pause the cluster node and failback any resources that were drained before the upgrade.

      `Resume-ClusterNode -Name Node1 -Failback Immediate`

9. Repeat the process above for each node in the Azure Stack HCI Cluster for upgrading all nodes in the cluster and re-register if found unregistered.


### Known Issues

* **Issue**: Node status may be incorrectly reported in Azure. ([Internal Documentation] (https://eng.ms/docs/cloud-ai-platform/azure-edge-platform-aep/aep-edge/support/azure-stack-css-wiki/azurestackhci/knownissue/disabled-firewall-rules-prevent-cluster-information-from-being-synced-to-azure))
Azure Stack HCI Cluster Resource shows only one node under 'Nodes' while all nodes are ARC enabled and connected.
Billing records may only be uploading from one node of the cluster.
Nodes may report being on different operating system versions from within the Azure portal, but all nodes are on the same version when viewing version information directly on each node.
Sync-AzureStackHCI only works on one node of the cluster.
Upon investigation, it may further be noticed that the node which is correctly reporting to Azure is the node the owns the core cluster resource.

* **Cause**: The firewall rules that allow the HCI service (hcisvc) to connect to the other nodes of the cluster may be disabled, thus preventing the service from being able to gather the required data from the nodes.
This is a known issue if upgrading from 22H2 to 23H2 (preview)
This issue has also been reported in 22H2 after an upgrade using ISO media from 21H2. The cause is currently unknown.

* **Mitigation**:
If the rules are disabled, enable them using the commands below.

>NOTE: The firewall rule associated with the IMDS service (AzsHci-ImdsAttestation-Allow-In) is disabled by default. This firewall rule only needs to be enabled if Azure Benefits is activated.

If activating all rules, use:

`Get-NetFirewallRule | where Name -like "*hci*" | Set-NetFirewallRule -Enabled True`

If activating all rules EXCEPT the IMDS rule, use:

`Get-NetFirewallRule | where Name -like "*hci*" | where Name -NotLike "*imds*" | Set-NetFirewallRule -Enabled True`