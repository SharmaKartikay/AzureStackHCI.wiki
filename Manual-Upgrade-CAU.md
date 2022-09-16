# Manually upgrading Azure Stack HCI OS using CAU

Customer who prefers to use command-line to upgrade the Azure Stack HCI OS can use CAU PowerShell and SConfig to orchestrate the OS Upgrades.

### Before you begin

1. The cluster nodes must be able to connect to Microsoft Update Servers.
2. Latest Quality Updates i.e. Monthly are already installed on all cluster nodes.

### Online Upgrade

To upgrade the cluster Online from Microsoft Update Servers the command listed below must be executed from a management server \ machine.

`Invoke-CauRun -Verbose -ClusterName NXC -CauPluginName Microsoft.RollingUpgradePlugin -CauPluginArguments @{'WUConnected'='True';'UpdateClusterFunctionalLevel'='$True';} -Force`

![image](https://user-images.githubusercontent.com/44971599/190673778-a89ef8f3-6572-404b-8840-370a80d1ee45.png)

### Offline Upgrade

When the cluster nodes are not connected to WU, after installing the latest Quality Updates, and the 21H2 setup media has been copied to a share that is accessible to the cluster nodes:
 

Invoke-CauRun –ClusterName <cluster_name> -CauPluginName Microsoft.RollingUpgradePlugin -CauPluginArguments @{ ‘WuConnected’=’false’;’PathToSetupMedia’=’\some\path\’; ’UpdateClusterFunctionalLevel’=’true’; } -Force

 

When the customer just does not want to use CAU for some reason, they can manually orchestrate the Feature Update using the following process (using SCONFIG option 6,3 or Setup.exe on each node)
 

Foreach node in the cluster:

Suspend-ClusterNode -Node <node> -Drain
Check suspend using Get-ClusterGroup – nothing should be running on the target node…
Run SCONFIG option 6.3 – OR- run setup.exe, choose the upgrade path in the UI, wait for reboot
Wait for storage jobs to complete (mirror repair to complete) by running Get-StorageJob until there are no jobs or all jobs complete
Resume-ClusterNode -Node <node> -Failback
When all nodes have been upgraded:

Update-ClusterFunctionalLevel
Update-StoragePool