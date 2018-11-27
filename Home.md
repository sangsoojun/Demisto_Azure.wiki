![](https://tatooine.demisto.com/#/WarRoom/playground/214@8841c788-61fc-4ae6-82c5-6cfb6ae01c6d)## Overview
---
This integration was integrated and tested with version 1.0 of Azure Compute
## Azure Compute Playbook
---
## Use cases
1. List all VM instances for a subscription
2. Start a specific VM instance
3. Power-off (stop) a specific VM instance
4. Retrieve information of a specific VM instance
5. Create a specific VM instance
---
---

## Configure Azure Compute on Demisto
---
1. Go to Microsoft Azure Portal and execute Cloud Shell
2. Execute the following command
![](https://res.cloudinary.com/soojun/image/upload/v1543282108/rbac_command_u2aidu.png)
3. Check the results

![](https://res.cloudinary.com/soojun/image/upload/v1543282172/rbac_result_uyykrx.png)

4. Go to Demisto and navigate to 'Azure Compute', click the 'integration instance settings' and match the results 
4.1. Type in the  “tenant” in the rbac command results in the ‘The tenant ID of the subscription’ section
4.2. Type in the “appId” in the rback command results in the ‘Application ID of the Azure Active Directory Registration’ section
4.3. Type in the “password” in the rbac command results in the ‘Client secret of the application’ section
4.4. Type in your subscription id in the ‘Subscription Id for the Azure subscription’ section

Click the ‘Test’ button. And if it has no errors, click the ‘Done’ button

## Configure Azure Compute on Demisto
---

1. Navigate to __Settings__ > __Integrations__ > __Servers & Services__.
2. Search for Azure Compute.
3. Click __Add instance__ to create and configure a new integration instance.
You should configure the following settings:
  * __Name__: a textual name for the integration instance.
  * __Host URL (e.g. https://graph.microsoft.com)__
  * __The tenant ID of the subscription__
  * __Application ID of the Azure Active Directory Registration__
  * __Client secret of the application__
  * __Subscription ID for the Azure subscription__
  * __Trust any certificate (unsecure)__
4. Click __Test__ to validate the URLs, token, and connection.

## Fetched Incidents Data
---

## Commands
---
You can execute these commands from the Demisto CLI, as part of an automation, or in a playbook.
After you successfully execute a command, a DBot message appears in the War Room with the command details.
1. azure-vm-list-instances
2. azure-vm-start-instance
3. azure-vm-poweroff-instance
4. azure-vm-get-instance-details
5. azure-vm-create-instance
### azure-vm-list-instances
---
List the VM instances in the Resource Group specified
##### Base Command
`azure-vm-list-instances`
##### Input
| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
| resource_group | Resource Group of the VMs | True | 
##### Context Output
| **Path** | **Type** | **Description** |
| --- | --- | --- |
| Azure.Compute.Name | string | Name of the virtual machine | 
| Azure.Compute.Location | string | Location of the Virtual Machine | 
| Azure.Compute.provisioning_State | string | Provisioning State of the VM | 
| Azure.Compute.Resource_Group | string | Resource group where the VM resides in | 
##### Command Example
![](https://res.cloudinary.com/soocloud/image/upload/v1541130448/listVM_command.png)
##### Context Example
![](https://res.cloudinary.com/soocloud/image/upload/v1541130698/listVM_contextdata.png)
##### Human Readable Output
![](https://res.cloudinary.com/soocloud/image/upload/v1541130698/listVM_humanreadable.png)
### azure-vm-start-instance
---
Start a specified VM in the Resource Group
##### Base Command
`azure-vm-start-instance`
##### Input
| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
| resource_group | Resource Group name where the VM resides  | True | 
| virtual_machine_name | Name of the VM to start  | True | 
##### Context Output
| **Path** | **Type** | **Description** |
| --- | --- | --- |
| Azure.Compute.Name | string | Name of the VM to start | 
| Azure.Compute.Resource_Group | string | Resource group the VM resides in. | 
##### Command Example
![](https://res.cloudinary.com/soocloud/image/upload/v1541131584/startVM-command.png)
##### Context Example
![](https://res.cloudinary.com/soocloud/image/upload/v1541131681/startVM-contextdata.png)
##### Human Readable Output
![](https://res.cloudinary.com/soocloud/image/upload/v1541131681/startVM-humanread.png)
### azure-vm-poweroff-instance
---
Stop a specified VM in the Resource Group
##### Base Command
`azure-vm-poweroff-instance`
##### Input
| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
| resource_group | Resource Group name where the VM resides | True | 
| virtual_machine_name | Name of the VM to be stopped  | True | 
##### Context Output
| **Path** | **Type** | **Description** |
| --- | --- | --- |
| Azure.Compute.Name | unknown | Name of the VM to start | 
| Azure.Compute.Resource_Group | unknown | Resource group the VM resides in. | 
##### Command Example
![](https://res.cloudinary.com/soocloud/image/upload/v1541130798/poweroffVM_command.png)
##### Context Example
![](https://res.cloudinary.com/soocloud/image/upload/v1541131319/poweroffVM_contextdata.png)
##### Human Readable Output
![](https://res.cloudinary.com/soocloud/image/upload/v1541130854/poweroffVM_humanreadable.png)
### azure-vm-get-instance-details
---
Get the properties of a specified Virtual Machine
##### Base Command
`azure-vm-get-instance-details`
##### Input
| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
| resource_group | Resource group where the VM resides | True | 
| virtual_machine_name | Name of the virtual machine whose details are needed | True | 
##### Context Output
| **Path** | **Type** | **Description** |
| --- | --- | --- |
| Azure.Compute.Name | string | Name of the VM to be powered off | 
| Azure.Compute.id | string | ID of the VM  | 
| Azure.Compute.Size | string | Size of the deployed VM | 
| Azure.Compute.OS | string | OS running in the specified VM | 
| Azure.Compute.ProvisioningState | string | Provisioning state of the deployed VM | 
| Azure.Compute.Location | string | Location that the specified VM is running in | 
##### Command Example
![](https://res.cloudinary.com/soocloud/image/upload/v1541132057/getVM-command.png)
##### Context Example
![](https://res.cloudinary.com/soocloud/image/upload/v1541132058/getVM-contextdata.png)
##### Human Readable Output
![](https://res.cloudinary.com/soocloud/image/upload/v1541132058/getVM-humanread.png)
### azure-vm-create-instance
---
Create a 2016-Datacentre Windows Server VM with DemistoUser as the Username
##### Base Command
`azure-vm-create-instance`
##### Input
| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
| resource_group | Resource group to create the VM | True | 
| virtual_machine_name | Name of the virtual machine to create | True | 
| location | Location to create the VM | True | 
| Nic_ID | Network Interface ID to link the VM with. This has to be created from the Azure Portal | True | 
| offer | Offering name of the image | True |
| publisher | Publisher Name of the image | True |
| sku | SKU of the image to be used | True |
| version | Version of the image | True |
| VM_Size | Size of the Virtual Machine to deploy | True |
##### Context Output
| **Path** | **Type** | **Description** |
| --- | --- | --- |
| Azure.Compute.Name | unknown | Name of the VM to start | 
| Azure.Compute.Resource_Group | unknown | Resource group the VM resides in. | 
##### Command Example
![](https://res.cloudinary.com/soojun/image/upload/v1543279243/createvm_command_morm21.png)
##### Context Example
![](https://res.cloudinary.com/soojun/image/upload/v1543279608/createvm_context_kyeznb.png)
##### Human Readable Output
![](https://res.cloudinary.com/soojun/image/upload/v1543279370/createvm_result_mox345.png)

## Additional information:

## Known limitations:
## Troubleshooting:

## Possible Errors (DO NOT PUBLISH ON ZENDESK):
* 'Error: %s\nDescription:%s' % (data.get('title'
* 'Error: %s\n' % (response['error']['message']
* 'Error: %s\n' % (response['error']['message']
* 'Error: %s\n' % (response['error']['message']
* 'Error: %s\n' % (response['error']['message']
* 'Error: %s\n' % (response['error']['message']
* 'Error in Authorization [%d] - %s' % (r.status_code, r.text
