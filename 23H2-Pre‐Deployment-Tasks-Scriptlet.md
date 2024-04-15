`#####*********************************************************************************************************************************************************************************#####
##### This script is supplied as best effort to reduce the manual efforts while deploying 23H2 Clusters that may require rebuilding and reconfiguring the machines before deployment. #####
#####                                                                                                                                                                                 #####
##### Run the parts of the script from a management machine to complete pre-deployment tasks before starting Deployment from Azure Portal.                                            #####
##### The IP addresses must be replaced with the Management IPs of the baremetal machines that will form a cluster.                                                                   #####
##### Using the IP Addresses curbs any DNS issues since the machines are domain joined.                                                                                               #####
#####*********************************************************************************************************************************************************************************#####

Enable-WSManCredSSP -Role Client -DelegateComputer * -Force
Enable-WSManCredSSP -Role Server -Force

#Supply the Local Administrator Credentials of the machines. It must be same for all the machines that will form the cluster.
$CREDS=(Get-Credential -Message "Local Administrator Account and Password")

#Enable RDP on the machines.
Invoke-Command -ComputerName 10.1.1.231,10.1.1.232,10.1.1.233 -Credential $CREDS -ScriptBlock{
# Set the path to the 'Terminal Services' registry key
$tsRegPath = "HKLM:\System\CurrentControlSet\Control\Terminal Server"
# Enable RDP
Set-ItemProperty -Path $tsRegPath -Name "fDenyTSConnections" -Value 0
# Enable NLA
Set-ItemProperty -Path "$tsRegPath\WinStations\RDP-Tcp" -Name "UserAuthentication" -Value 1
# Restart the Terminal Services service for the changes to take effect
Restart-Service -Name TermService -Force
}

#Install the module AzsHCI.ARCinstaller module, if already installed it will install the latest version.
Invoke-Command -ComputerName 10.1.1.231,10.1.1.232,10.1.1.233 -Credential $CREDS -ScriptBlock{
Install-Module AzsHCI.ARCinstaller -FORCE
}

#Reboot each server.
Invoke-Command -ComputerName 10.1.1.231,10.1.1.232,10.1.1.233 -Credential $CREDS -ScriptBlock{
Restart-Computer -FORCE
}

#Install App Compat FOD for Minimum Shell.
Invoke-Command -ComputerName 10.1.1.231,10.1.1.232,10.1.1.233 -Credential $CREDS -ScriptBlock{
Add-WindowsCapability -Online -Name ServerCore.AppCompatibility~~~~0.0.1.0
}

#Install Failover Clustering and Hyper-V.
Invoke-Command -ComputerName 10.1.1.231,10.1.1.232,10.1.1.233 -Credential $CREDS -ScriptBlock{
bcdedit /SET HYPERVISORLAUNCHTYPE AUTO
Install-WindowsFeature -Name Failover-Clustering -IncludeAllSubFeature -IncludeManagementTools
Install-WindowsFeature -Name Hyper-V -IncludeAllSubFeature -IncludeManagementTools -restart
}

#Install the required PS Modules, if already installed it will install the latest and will use them in later steps.
Invoke-Command -ComputerName 10.1.1.231,10.1.1.232,10.1.1.233 -Credential $CREDS -ScriptBlock{
#Register PSGallery as a trusted repo
#Register-PSRepository -Default -InstallationPolicy Trusted
#Install Arc registration script from PSGallery 
Install-Module AzsHCI.ARCinstaller -FORCE
#Install required PowerShell modules in your node for registration
Install-Module Az.Accounts -Force
Install-Module Az.ConnectedMachine -Force
Install-Module Az.Resources -Force
}


#Enroll Arc before starting Deployment from Azure Portal.
Invoke-Command -ComputerName 10.1.1.231,10.1.1.232,10.1.1.233 -Credential $CREDS -ScriptBlock{
$Subscription = "b37c2031-8a5d-4a5a-872d-403dbf403410"
$RG = "WORKSPACE-23H2"
$Tenant = "f67bb77d-e94c-49a5-ba5a-92300e68498a"
Connect-AzAccount -SubscriptionId $Subscription -TenantId $Tenant -DeviceCode

#Register Resource Providers on the Subscription
Register-AzResourceProvider -ProviderNamespace "Microsoft.HybridCompute"
Register-AzResourceProvider -ProviderNamespace "Microsoft.GuestConfiguration"
Register-AzResourceProvider -ProviderNamespace "Microsoft.HybridConnectivity"
Register-AzResourceProvider -ProviderNamespace "Microsoft.AzureStackHCI"

$ARMtoken = (Get-AzAccessToken).Token
$id = (Get-AzContext).Account.Id
Invoke-AzStackHciArcInitialization -SubscriptionID $Subscription -ResourceGroup $RG -TenantID $Tenant -Region WESTEUROPE -Cloud "AzureCloud" -ArmAccessToken $ARMtoken -AccountID $id -VERBOSE
}

#Remove Arc if there were deployment failures.
Invoke-Command -ComputerName 10.1.1.231,10.1.1.232,10.1.1.233 -Credential $CREDS -ScriptBlock{
$Subscription = "b37c2031-8a5d-4a5a-872d-403dbf403410"
$RG = "WORKSPACE-23H2"
$Tenant = "f67bb77d-e94c-49a5-ba5a-92300e68498a"
Connect-AzAccount -SubscriptionId $Subscription -TenantId $Tenant -DeviceCode

$ARMtoken = (Get-AzAccessToken).Token
$id = (Get-AzContext).Account.Id
Remove-AzStackHciArcInitialization -SubscriptionID $Subscription -ResourceGroup $RG -TenantID $Tenant -Cloud AzureCloud -ArmAccessToken $ARMtoken -AccountID $id
Remove-AzResourceGroup -NAME $RG -FORCE
}

#Uninstall Azure Connected Machine Agent (Arc Agent) which will be installed automatically when you Enroll into arc again and will use the last supported version for deployment and curb failures.
Invoke-Command -ComputerName 10.1.1.231,10.1.1.232,10.1.1.233 -Credential $CREDS -ScriptBlock{
cmd /c MsiExec.exe /q /x "{3B803BB6-5030-4949-9410-A3293889D71F}"
}

#Reset VLAN ID On SMB Adapters for (Nested Virtualization Lab test Deployments Only)
Invoke-Command -ComputerName 10.1.1.231,10.1.1.232,10.1.1.233 -Credential $CREDS -ScriptBlock{
Get-NetAdapterAdvancedProperty -Name SMB* -DisplayName 'VLAN ID'
#Set-NetIntent -Name smb -StorageVlans 0
#Reset-NetAdapterAdvancedProperty -DisplayName 'VLAN ID' -Name SMB*
#Get-NetAdapterAdvancedProperty -Name SMB* -DisplayName 'VLAN ID'
Restart-NetAdapter -Name SMB1
Pause
Restart-NetAdapter -Name SMB2
}`