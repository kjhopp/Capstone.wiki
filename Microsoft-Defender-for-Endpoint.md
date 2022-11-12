> Made for enterprise networks and is an endpoint security platform that helps enterprise networks prevent, detect, investigate, and respond to advanced threats

## Investigation - Incident
* Manual investigations -- can click to get more info about the incident, machines involved and can show the incident scope and find a root cause for the 
* On the Incidents page, they have a high level overview of alerts on the device
* Open Alert Page -- shows recommended actions, description, severity, alert context and the status of the alert
* There also is a process tree that shows each step in the incident
* You can find more information about the specific file and any incidents relating to specific files on your organization
* Incidents queue shows any incidents that were flagged on any device in the network and it helps prioritize all alerts
* All incidents are named in plain English to give you a breakdown of what occurred -- malicious or non-malicious
* There are MITRE ATT&CK techniques in the device timeline that will break down techniques used such as lateral tool transfer and will link to documentation on that specific Mitre technique

## Alert Handling
* Alert page has alert title, affected assets, alert story and the details panel
* The ATP alert categories are now the same as [MITRE ATT&CK Framework Tactics](https://attack.mitre.org/tactics/enterprise/)
* These alerts have the alert category which shows the kill chain stage with that specific alert
* It will show alerts like this: 
* ![image](https://user-images.githubusercontent.com/56058382/201430467-90deb6ba-4b5f-42d8-98d5-5c7cec3658d5.png)
* You can also take action from this alert page from that certain alert
* Can change what you are alerted on based on severity or specific devices on a network

## Automated Investigation and Remediation
* There is a feature that can be set up with alerts to automatically remediate different threats in the environment
* The AI looks at the scope of the event and makes sure that it has been handled and contained
* There are options to require approval for remediation, approval for non-temp folders remediation, approval for core folder remediation and to remediate threats automatically
* All of the remediations that were remediated will be under "Automated Investigations" with all the information about the threats 

## Indicators of Compromise
* Gives security operations the ability to set indicators for block and detection
* In Microsoft Defender for Endpoint you can create different indicators that can also work with the automated investigation and remediation tool
* Microsoft Defender Antivirus also uses IOCs
* You can also import a list of IoCs from outside sources
* The actions available when creating IoC: allow, audit, warn, block execution, block and remediate

## Grant and Control Access
* Assign user access -- either full access and read-only access through Azure Powershell
* For read and write access: `Add-MsolRoleMember -RoleName "Security Administrator" -RoleMemberEmailAddress "secadmin@Contoso.onmicrosoft.com"`
* For read-only access: `Add-MsolRoleMember -RoleName "Security Reader" -RoleMemberEmailAddress `"reader@Contoso.onmicrosoft.com"`
* There is tagging for Role Based Access Control 
* [Tagging Documentation](https://techcommunity.microsoft.com/t5/microsoft-defender-for-endpoint/how-to-use-tagging-effectively-part-1/ba-p/1964058)

## Next-Generation Protection
* Microsoft Defender Antivirus is automatically installed on all endpoints with Windows 10 or newer, Windows Server 2022, Windows Server 2019, Windows Server 2016, Windows Server version 1803
* You can view the protection status with the Powershell command: `Get-MpComputerStatus`
* Can also look into TaskManager or Powershell to see if Microsoft Defender Antivirus is working (`Get-Process`
* Different types of file threats: no file activity performed, indirect file activity, files required to operate
* Microsoft Defender for Endpoint claims they protect against new and emerging threats

## Query Language and API
* 