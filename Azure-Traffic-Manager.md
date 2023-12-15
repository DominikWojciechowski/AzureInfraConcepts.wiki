## Introduction

Azure Traffic Manager is a DNS-based traffic load balancer. This service allows you to distribute traffic to your public facing applications across the global Azure regions. Traffic Manager also provides your public endpoints with high availability and quick responsiveness.

## Features

1. Support multiple types of backends which are public:
   - Azure Endpoint - Cloud service, App service, App Service slot, Public IP address
   - External Endpoint - FQDN, IPv4, IPv6
   - Nested Endpoint - Another Traffic Manager Profile
1. Multiple [routing methods](https://learn.microsoft.com/en-us/azure/traffic-manager/traffic-manager-routing-methods)
   - Priority - (1->1000)
   - Weighted - (1000->1)
   - Performance - (Latency to backend service)
   - Geographic - (Geography assignment)
   - Subnet - (Client IP addresses mapping)
   - MultiValue - (All above mixed but only with IP backends)

## When (not) to use

1. All backend services must be **public**. You cannot use it for private services. 
1. Supports Azure Native services but also other on-prem or other clouds endpoints.

## Components

Azure Traffic Manager includes a few key components. These components can be configured in your subscription through the Azure portal, Azure CLI, Azure PowerShell, Resource Manager Templates or appropriate alternatives.

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/ba264e94-ed2e-4a7f-b3da-611b0cebf5a8)

1. DNS Name - Public DNS name to access Traffic Manager from the internet
2. Endpoints - Specifies target endpoints with routing parameters
3. Configuration - Defines basic routing and monitoring settings 
4. Traffic View - Graphical representation of traffic history
5. Real user measurement - Web based script to be embeded for monitoring on target websites

## Scenarios

### 1. Load balancing for Azure Endpoints

As a target endpoints use Cloud service, App service, App Service slot or Public IP address. 

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/aa3914e1-778d-4c9b-b0dc-c95d901741b2)

### 2. Load balancing for External Endpoints

As a target endpoints use any FQDN, IPv4, IPv6 which is accessible globally via the internet. It could be on-prem environment, other cloud or Azure. 

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/5ec4b3aa-2dbd-4bc9-9724-7a61432451fe)

### 3. Load balancing for Nested Endpoints

As a target endpoints use other Traffic Manager profiles. Each of them can have different settings, rules and targets.

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/fda5a587-4a6a-4ecb-88b9-43b943c12b4d)

### 4. Load balancing for mixed setup using all possible backends

Use one Traffic Manager for many target backends

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/e5e7502b-8b4b-4f83-95c5-ef8b0d919b76)

### 5. Private load balancing

This scenario is NOT supported. The traffic manager is DNS based service and all backend services must be public.

## References

1. [Microsoft - Traffic Manager product overview](https://azure.microsoft.com/en-us/products/traffic-manager)
2. [Microsoft Learn - Traffic Manager documentation](https://learn.microsoft.com/en-us/azure/traffic-manager)