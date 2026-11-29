# Cybersecurity-Azure-Lab
I built this lab to practice using Microsoft Azure, basic networking, playbooks, bicep, KQL, basic governance with Azure policies and RBAC, etc.

##Disclaimer: Please read the WriteUp for a more detailed explanation with screenshots:
![WriteUp](WriteUp.pdf) for more info

## Intro
This is a personal project that i am undertaking independently to learn how to properly use Azure and tools within Azure, including bicep, log analytics, KQL, Sentinel, Bastion, playbooks, Azure Policies and RBAC.

My aim is to make a vulnerable SSH server, exposed to the internet. I will collect and analyse logs from VMs, create a Sentinel analytics rule to automatically raise incidents when attempts to brute force the password auth for ssh are detected, and create a playbook to block attacker IP addresses automatically.

Due to tight cost restraints (I am working solely off the free £150 credit that Azure gives new users for 1 month) I will be using bicep to deploy/create the resources for this project, this is so I can tear everything down and only have resources deployed and running for short time periods when I want to actually collect and analyse logs, test the playbooks, etc.

## Overall architecture
### Resource group for the lab
This resource group will contain;
- Vnet with 3 subnets, 1 subnet for the honeynet, 1 subnet for a private internal network that shouldn't get compromised, and 1 for Azure Bastion.
- 3 NSGs, 1 for the honeynet subnet, 1 for the internal subnet, and 1 for AzureBastionSubnet.
- Outgoing traffic from the honeynet to the internal subnet will be blocked.
- Outgoing traffic from the internal subnet to the honeynet will be blocked.
- The Public subnet will have a vulnerable SSH server that allows for password authentication and is exposed to the internet.
- The internal subnet will have 1 "canary" vm within it, this should not get attacked/compromised, if it does then I know I've done something wrong.
- Bastion for remotely accessing the vms.

### Resource group for monitoring the lab
This resource group will contain;
- log analytics.
- Sentinel.
- Data collection rule.
- Playbook for blocking attacker IP addresses.

##Architecture Diagram
Please see the Architecture diagram in this repository for a more clear overview:
![Architecture diagram](ArchitectureDiagram.drawio.png)

##Deploying everything:
###Command to run:
This command may have to be run twice, this is due to how long it takes for Azure to recognise that a new table has been added into the log analytics workspace.
-az deployment sub create --location ukwest --template-file infra/main.bicep --parameters sshPubKey="$(cat ~/.ssh/PubKeyFile.pub)" adminPassword="ExamplePassword123"

###Warnings:
-In the MS Defender portal you'll have to go into SIEM settings and connect the log analytics workspace through the GUI.
-The analytics rule is not deployed automatically, I made this manually through the Defender portal GUI, read ![WriteUp](WriteUp.pdf) for more info.

###RBAC roles to assign:
-At the subscription level, go to IAM, and assign Network Contributor to the playbook(Logic App), so it can modify NSG rules.
-At the subscription level, go to IAM, and assign Microsoft Sentinel Contributor to your user account.
-At the subscription level, go to IAM, and assign Microsoft Sentinel Automation Contributor to your user account.
