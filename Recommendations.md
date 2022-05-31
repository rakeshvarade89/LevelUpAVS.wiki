## Planning phase

1. Identify the Azure subscription, resource group, region, and resource name
1. Identify the size hosts and determine the number of clusters and hosts
1. Request a host quota for eligible Azure plan
1. Identify the /22 CIDR IP segment for private cloud management
1. Identify a single network segment
1. Define the virtual network gateway
1. Define VMware HCX network segments
1. Discovery and Assessment: [Check pre-requisite](https://docs.microsoft.com/en-us/azure/migrate/migrate-appliance) for discovery and assessment

## Identity
1. Don't use cloudadmin account for day-to-day operations.
2. You can use Run Command in AVS for adding external identity source for vCenter Server.

## Networking
Recommended to use Hub and Spoke model
Hub Network will host Firewall, shared subnet, Bastion Host or Jumbox, App Gateway<br> 
Spoke network will have other PaaS services hosted

![image](https://user-images.githubusercontent.com/47140717/171122868-09df64e0-4bd3-4a10-adc7-9c45e24fafbf.png)


## Governance:
1. 
