# Manually upgrading Azure Stack HCI OS using CAU

Customer who prefers to use command-line to upgrade the Azure Stack HCI OS can use CAU PowerShell and SConfig to orchestrate the OS Upgrades.

### Before you begin

1. The cluster nodes must be able to connect to Microsoft Update Servers.
2. Latest Quality Updates i.e. Monthly are already installed on all cluster nodes.

### Online Upgrade

To upgrade the cluster Online from Microsoft Update Servers the command listed below must be executed from a management server \ machine.

`Invoke-CauRun -Verbose -ClusterName NXC -CauPluginName Microsoft.RollingUpgradePlugin -CauPluginArguments @{'WUConnected'='True';'UpdateClusterFunctionalLevel'='True';} -Force`

**Upgrade Started**

![image](https://user-images.githubusercontent.com/44971599/190673778-a89ef8f3-6572-404b-8840-370a80d1ee45.png)

**Upgrade Finished**

![image](https://user-images.githubusercontent.com/44971599/190680280-70b055d4-af4a-4cfa-9a82-d66e5c1cf7ac.png)

### Offline Upgrade

When the cluster nodes are in disconnected environment and cannot connect to Microsoft Update Servers an in-place upgrade using CAU can be initiated by specifying a network share path of the extracted or mounted ISO accessible to the cluster nodes. Below is the command for reference.

`Invoke-CauRun -ClusterName <cluster_name> -CauPluginName Microsoft.RollingUpgradePlugin -CauPluginArguments @{ 'WuConnected'='false';'PathToSetupMedia'='\\Share\MountedSetupMedia\'; 'UpdateClusterFunctionalLevel'='true'; } -Force`

![image](https://user-images.githubusercontent.com/44971599/190685811-1dc32fdb-4b71-4edc-96f0-3e10609b4e06.png)

### Upgrading Manually using SConfig

If you do not want to use CAU for some reason, you may manually orchestrate the Feature Update using the following process (using SCONFIG option 6,3 or Setup.exe on each node as explained in Upgrading using an ISO section.)
 
Foreach node in the cluster follow these steps.

1. Suspend \ Pause the Cluster Node while draining all resources running on the node.

      `Suspend-ClusterNode -Node <node> -Drain -Wait`

2. Check all resources have been successfully drained and the output of the command should show all groups on other cluster nodes.

      `Get-ClusterGroup`

3. Run SCONFIG option 6.3, wait for reboot to occur.
4. Wait for storage jobs to complete (mirror repair to complete) by running the command below until all jobs are complete.

      `Get-StorageJob`

5. Resume the Cluster Node post successful upgrade.

      `Resume-ClusterNode -Node <node> -Failback`

6. When all nodes have been successfully upgraded run the two commands to update the Cluster Functional Level and Storage Pool.

      `Update-ClusterFunctionalLevel`

      `Update-StoragePool`
