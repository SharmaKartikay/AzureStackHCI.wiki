# Welcome to the AzureStackHCI Deployment and In-Place Upgrade Guide

## Upgrading using an ISO file from Azure Stack HCI OS version 20H2 to 21H2.

Before Upgrading the Azure Stack HCI OS to a newer version manually using the ISO method, it is recommended to upgrade the Azure Stack HCI Cluster Nodes using conventional upgrade methods such as Windows Admin Center or Cluster Aware Updating which will orchestrate the upgrade of each cluster node seamlessly and will allow for the latest image to be downloaded from the Microsoft Update Servers on the internet.

**Note:** Feature updates i.e. the OS version updates are not currently supported through WSUS and hence for any disconnected Azure Stack HCI Environments a manual upgrade using an ISO will be employed.

### Before you begin
1. Download the latest Azure Stack HCI ISO from: [Download Azure Stack HCI Operating System ISO](https://azure.microsoft.com/products/azure-stack/hci/hci-download/)
2. Ensure each cluster node is at the same Security Update \ Monthly Rollup \ Patch level.
3. The cluster nodes must all be installed with latest Hardware Updates i.e. BIOS \ Firmware.

### Starting the In-Place Upgrade
1. Pause and Drain the Cluster Node you are going to upgrade using the PowerShell command:-

> `Suspend-ClusterNode -Name Node1 -Drain -Wait`

2. 