## Overview
---
This integration was integrated and tested with version xx of Azure - Security Center
## Azure - Security Center Playbook
---
## Use cases
---

## Configure Azure - Security Center on Demisto
---

1. Navigate to __Settings__ > __Integrations__ > __Servers & Services__.
2. Search for Azure - Security Center.
3. Click __Add instance__ to create and configure a new integration instance.
You should configure the following settings:
  * __Name__: a textual name for the integration instance.
  * __Client ID.__
  * __Client Secret.__
  * __Subscription ID.__
  * __Tenant ID.__
4. Click __Test__ to validate the URLs, token, and connection.

## Fetched Incidents Data
---

## Commands
---
You can execute these commands from the Demisto CLI, as part of an automation, or in a playbook.
After you successfully execute a command, a DBot message appears in the War Room with the command details.
1. azure-sc-alert-list
2. azure-sc-alert-get
3. azure-sc-alert-update
4. azure-sc-location-list
5. azure-sc-atp-update
6. azure-sc-atp-get
7. azure-sc-aps-update
8. azure-sc-aps-get
9. azure-sc-aps-list
10. azure-sc-ipp-get
11. azure-sc-ipp-list
12. azure-sc-jit-get
13. azure-sc-jit-list
14. azure-sc-jit-initiate
15. azure-sc-jit-delete
16. azure-sc-storage-list
### azure-sc-alert-list
---
List alerts for the subscription with specified filters.
##### Base Command
`azure-sc-alert-list`
##### Input
| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
| resourceGroupName | The name of the resource group within the user's subscription. The name is case insensitive. | False | 
| ascLocation | The location where ASC stores the data of the subscription. can be retrieved from Get locations. Cannot to be used without resourceGroupName. | False | 
| filter | OData filter | False | 
| select | OData select | False | 
| expand | OData expand | False | 
##### Context Output
| **Path** | **Type** | **Description** |
| --- | --- | --- |
| Azure.Alert.AlertDisplayName | string | Display name of the alert | 
| Azure.Alert.CompromisedEntity | string | The entity that the incident happened on | 
| Azure.Alert.DetectedTimeUtc | date | The time the incident was detected by the vendor | 
| Azure.Alert.ReportedSeverity | string | Estimated severity of this alert | 
| Azure.Alert.State | string | State of the alert (Active, Dismissed etc.) | 
| Azure.Alert.Name | string | Resource name | 
##### Command Example
##### Context Example
##### Human Readable Output

### azure-sc-alert-get
---
Get an alert information.
##### Base Command
`azure-sc-alert-get`
##### Input
| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
| alertName | Name of Alert object. | True | 
| ascLocation | Location of where ASC stores the data of the subscription. | True | 
| resourceGroupName | Name of resource group. | False | 
##### Context Output
| **Path** | **Type** | **Description** |
| --- | --- | --- |
| Azure.Alert.AlertDisplayName | string | Display name of the alert | 
| Azure.Alert.CompromisedEntity | string | The entity that the incident happened on | 
| Azure.Alert.Description | string | Description of the incident and what it means | 
| Azure.Alert.DetectedTimeUtc | date | The time the incident was detected by the vendor | 
| Azure.Alert.ReportedTimeUtc | date | The time the incident was reported to Microsoft.Security in UTC | 
| Azure.Alert.ReportedSeverity | string | Estimated severity of this alert | 
| Azure.Alert.ConfidenceScore | string | level of confidence we have on the alert | 
| Azure.Alert.State | string | State of the alert (Active, Dismissed etc.) | 
| Azure.Alert.ActionTaken | string | The action that was taken as a response to the alert (Active, Blocked etc.) | 
| Azure.Alert.CanBeInvestigated | boolean | Whether this alert can be investigated with Azure Security Center | 
| Azure.Alert.RemediationSteps | string | Recommended steps to reradiate the incident | 
| Azure.Alert.VendorName | string | Name of the vendor that discovered the incident | 
| Azure.Alert.AssociatedResource | string | Azure resource ID of the associated resource | 
| Azure.Alert.AlertName | string | Name of the alert type | 
| Azure.Alert.InstanceId | string | Instance ID of the alert. | 
| Azure.Alert.Name | string | Resource name | 
| Azure.Alert.Id | string | Resource Id | 
| Azure.Alert.SubscriptionId | string | Azure subscription ID of the resource that had the security alert or the subscription ID of the workspace that this resource reports to. | 
| Azure.Alert.Entity.Type | string | Type of entity | 
| Azure.Alert.Entity.Content | string | Depends of type of entity, simply dump json data。 | 
##### Command Example
##### Context Example
##### Human Readable Output

### azure-sc-alert-update
---
Update an alert in security center.
##### Base Command
`azure-sc-alert-update`
##### Input
| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
| ascLocation | Location of where ASC stores the data of the subscription | True | 
| alertName | Name of Alert object | True | 
| alertUpdateActionType | Type of the action to do on the alert. | True | 
| resourceGroupName | The name of the resource group within the user's subscription. The name is case insensitive. | False | 
##### Context Output
There is no context output for this command.
##### Command Example
##### Context Example
##### Human Readable Output

### azure-sc-location-list
---
List all locations in the configured subscription.
##### Base Command
`azure-sc-location-list`
##### Input
| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
-
##### Context Output
| **Path** | **Type** | **Description** |
| --- | --- | --- |
| Azure.Location.HomeRegionName | string | Name of Location's Home Region. | 
| Azure.Location.Name | string | Resource Name | 
| Azure.Location.Id | string | Resource Id | 
##### Command Example
##### Context Example
##### Human Readable Output

### azure-sc-atp-update
---
Update Advanced Threat Detection settings.
##### Base Command
`azure-sc-atp-update`
##### Input
| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
| resourceGroupName | Name of the resource group. | True | 
| settingName | Name of Advanced Threat Detection setting, default setting's name is 'current'. | False | 
| storageAccount | Name of a storage in your azure account. | True | 
| isEnabled | Indicates whether Advanced Threat Protection is enabled. | True | 
##### Context Output
| **Path** | **Type** | **Description** |
| --- | --- | --- |
| Azure.Atp.Id | string | Resource Id. | 
| Azure.Atp.Name | string | Resource Name. | 
| Azure.Atp.IsEnabled | string | Indicates whether Advanced Threat Protection is enabled. | 
##### Command Example
##### Context Example
##### Human Readable Output

### azure-sc-atp-get
---
Get the Advanced Threat Protection setting.
##### Base Command
`azure-sc-atp-get`
##### Input
| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
| resourceGroupName | Name of the resource group. | True | 
| settingName | Name of Advanced Threat Detection setting, default setting's name is 'current'. | False | 
| storageAccount | Name of a storage in your azure account. | True | 
##### Context Output
| **Path** | **Type** | **Description** |
| --- | --- | --- |
| Azure.Atp.Id | string | Resource Id. | 
| Azure.Atp.Name | string | Resource Name. | 
| Azure.Atp.IsEnabled | string | Indicates whether Advanced Threat Protection is enabled. | 
##### Command Example
##### Context Example
##### Human Readable Output

### azure-sc-aps-update
---
Update a specific auto provisioning setting.
##### Base Command
`azure-sc-aps-update`
##### Input
| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
| settingName | Name of the Auto provisioning setting, default setting's name is 'default'. | False | 
| autoProvision | Describes what kind of security agent provisioning action to take, e.g., Off or On. | True | 
##### Context Output
| **Path** | **Type** | **Description** |
| --- | --- | --- |
| Azure.AutoProvisionSetting.Name | string | Display name of the setting. | 
| Azure.AutoProvisionSetting.AutoProvision | string | Display what kind of security agent provisioning action to take-> either On/Off. | 
| Azure.AutoProvisionSetting.Id | string | Resource id of the setting. | 
##### Command Example
##### Context Example
##### Human Readable Output

### azure-sc-aps-get
---
Get details of a specific auto provisioning setting.
##### Base Command
`azure-sc-aps-get`
##### Input
| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
| settingName | Name of the Auto provisioning setting, default setting's name is 'default'. | False | 
##### Context Output
| **Path** | **Type** | **Description** |
| --- | --- | --- |
| Azure.AutoProvisionSetting.Name | string | Display name of the setting. | 
| Azure.AutoProvisionSetting.AutoProvision | string | Display what kind of security agent provisioning action to take-> either On/Off. | 
| Azure.AutoProvisionSetting.Id | string | Resource id of the setting. | 
##### Command Example
##### Context Example
##### Human Readable Output

### azure-sc-aps-list
---
Get details of a specific auto provisioning setting.
##### Base Command
`azure-sc-aps-list`
##### Input
| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
-
##### Context Output
| **Path** | **Type** | **Description** |
| --- | --- | --- |
| Azure.AutoProvisionSetting.Name | string | Display name of the setting. | 
| Azure.AutoProvisionSetting.AutoProvision | string | Display what kind of security agent provisioning action to take-> either On/Off. | 
| Azure.AutoProvisionSetting.Id | string | Resource id of the setting. | 
##### Command Example
##### Context Example
##### Human Readable Output

### azure-sc-ipp-get
---
Get details of a specific auto provisioning setting.
##### Base Command
`azure-sc-ipp-get`
##### Input
| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
| policyName | Name of the information protection policy. | True | 
| managementGroup | Name of management group which may contain multiple subscriptions. | False | 
##### Context Output
| **Path** | **Type** | **Description** |
| --- | --- | --- |
| Azure.Ipp.Name | string | Display name of the policy. | 
| Azure.Ipp.LabelsDeteil | string | Summary of all sensitivity labels in [(labelName, enabledState)] format. | 
| Azure.Ipp.Id | string | Resource ID of the policy. | 
| Azure.Ipp.Informationtype.Displayname | string | The name of the information type. | 
| Azure.Ipp.Informationtype.Enabled | boolean | Indicates whether the information type is enabled or not. | 
| Azure.Ipp.Informationtype.Custom | boolean | Indicates whether the information type is custom or not. | 
| Azure.Ipp.Informationtype.Keywords | string | The information type keywords, in [(pattern, custom, canBeNumeric)] format. | 
| Azure.Ipp.Informationtype.RecommendedLabelId | string | The recommended label id to be associated with this information type. | 
##### Command Example
##### Context Example
##### Human Readable Output

### azure-sc-ipp-list
---
List all Information Protection Policies within the configured subsription or a specific management group.
##### Base Command
`azure-sc-ipp-list`
##### Input
| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
| managementGroup | Name of management group which may contain multiple subscriptions. | False | 
##### Context Output
| **Path** | **Type** | **Description** |
| --- | --- | --- |
| Azure.Ipp.Name | string | Display name of the policy. | 
| Azure.Ipp.Labels | string | Names of all sensitivity labels. | 
| Azure.Ipp.InformationTypes | string | Names of all information type. | 
| Azure.Ipp.Id | string | Resouce ID of policy. | 
##### Command Example
##### Context Example
##### Human Readable Output

### azure-sc-jit-get
---
Get policy for protecting resources using Just-in-Time access control for the subscription, location.
##### Base Command
`azure-sc-jit-get`
##### Input
| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
| ascLocation | The location where ASC stores the data of the subscription. can be retrieved from Get locations. | True | 
| resourceGroupName | The name of the resource group within the user's subscription. | True | 
| policyName | Name of a Just-in-Time access configuration policy, default policy is 'default'. | False | 
##### Context Output
| **Path** | **Type** | **Description** |
| --- | --- | --- |
| Azure.JitPolicy.Name | string | Display name of the policy. | 
| Azure.JitPolicy.ProvisioningState | string | Provisioning state of the Just-in-Time policy. | 
| Azure.JitPolicy.Location | string | Location where the resource is stored. | 
| Azure.JitPolicy.Kind | string | Kind of the policy resource. | 
| Azure.JitPolicy.Id | string | Id of the policy resource. | 
| Azure.JitPolicy.Rules.VmId | string | Resource ID of the virtual machine that is linked to this policy rule. | 
| Azure.JitPolicy.Rules.Ports | string | Port configurations for the virtual machine, print in the format: (portNum, protocol, allowedAddress, maxReqDuration), multiple ports will be splitted by comma. | 
| Azure.JitPolicy.Requests.VirtualMachines | string | The involved virtual machines in the request, print in the format: [vmName, (portNum, allowedAddress, status)], multiple vms are splitted by comma. | 
| Azure.JitPolicy.Requests.Requestor | string | The identity of the person who made the request. | 
| Azure.JitPolicy.Requests.StartTimeUtc | date | The start time of the request in UTC. | 
##### Command Example
##### Context Example
##### Human Readable Output

### azure-sc-jit-list
---
List all policies for protecting resources using Just-in-Time access control.
##### Base Command
`azure-sc-jit-list`
##### Input
| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
| ascLocation | The location where ASC stores the data of the subscription. can be retrieved from Get locations. | False | 
| resourceGroupName | The name of the resource group within the user's subscription. The name is case insensitive. | False | 
##### Context Output
| **Path** | **Type** | **Description** |
| --- | --- | --- |
| Azure.JitPolicy.Name | string | Display name of the policy. | 
| Azure.JitPolicy.Rules | string | Access rules for Microsoft.Compute/virtualMachines resource. Display in the format: (VMName: allowPort1,...), multiple rules are splitted by comma. | 
| Azure.JitPolicy.Location | string | Location where the resource is stored. | 
| Azure.JitPolicy.Kind | string | Kind of the policy resource. | 
##### Command Example
##### Context Example
##### Human Readable Output

### azure-sc-jit-initiate
---
Initiate an access on a JIT network access policy.
##### Base Command
`azure-sc-jit-initiate`
##### Input
| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
| ascLocation | The location where ASC stores the data of the subscription. can be retrieved from Get locations. | True | 
| resourceGroupName | The name of the resource group within the user's subscription. | True | 
| policyName | Name of a Just-in-Time access configuration policy, default policy is 'default'. | False | 
| vmId | Resource ID of the virtual machine that is linked to this policy. | True | 
| port | The port to requested to acess. | True | 
| sourceAddress | IP addresses that are requesting authority to access. Should be an IP address or CIDR, for example "192.168.0.3" or "192.168.0.0/16". Default is wildcard *.. | False | 
| duration | Duration of access to be requested. In ISO 8601 duration format. Should be less than maxDuration of policy. Default value is 1 hour(PT1H). | False | 
##### Context Output
| **Path** | **Type** | **Description** |
| --- | --- | --- |
| Azure.JitPolicy.Initiate.VmId | string | Resource ID of the virtual machine that is linked to this policy rule. | 
| Azure.JitPolicy.Initiate.PortNum | string | The port that is opened for the virtual machine in the request. | 
| Azure.JitPolicy.Initiate.AllowedSourceAddress | string | Mutually exclusive with the "allowedSourceAddressPrefixes" parameter. Should be an IP address or CIDR, for example "192.168.0.3" or "192.168.0.0/16". | 
| Azure.JitPolicy.Initiate.Requestor | string | The identity of the person who made the request. | 
| Azure.JitPolicy.Initiate.Status | string | The status of the port.. | 
| Azure.JitPolicy.Initiate.EndTimeUtc | date | The end time of the request in UTC. | 
##### Command Example
##### Context Example
##### Human Readable Output

### azure-sc-jit-delete
---
Delete a Just-in-Time access control policy.
##### Base Command
`azure-sc-jit-delete`
##### Input
| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
| ascLocation | The location where ASC stores the data of the subscription. can be retrieved from Get locations. | True | 
| resourceGroupName | The name of the resource group within the user's subscription. | True | 
| policyName | Name of a Just-in-Time access configuration policy. | True | 
##### Context Output
There is no context output for this command.
##### Command Example
##### Context Example
##### Human Readable Output

### azure-sc-storage-list
---
List all the storage accounts available under the subscription.
##### Base Command
`azure-sc-storage-list`
##### Input
| **Argument Name** | **Description** | **Required** |
| --- | --- | --- |
-
##### Context Output
| **Path** | **Type** | **Description** |
| --- | --- | --- |
| Azure.Storage.Name | string | Name of the storage account. | 
| Azure.Storage.ResourceGroupName | string | Names of the resource group attached. | 
| Azure.Storage.Location | string | The geo-location where the resource lives. | 
##### Command Example
##### Context Example
##### Human Readable Output


## Additional information:

## Known limitations:
## Troubleshooting:

## Possible Errors (DO NOT PUBLISH ON ZENDESK):
* 'Please make sure to approve the app and provide the tenantId, clientId and clientSecret.'
* 'Error: %s\nDescription:%s' % (data.get('title'
* 'Error in API call to Azure Security Center [%d] - %s' % (r.status_code, r.text
* 'Please make sure to approve the app and provide the tenantId, clientId and clientSecret.'
* 'Error: %s\nDescription:%s' % (data.get('title'
