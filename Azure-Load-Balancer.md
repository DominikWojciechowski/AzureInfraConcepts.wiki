## Introduction

Azure Load Balancer operates at **layer 4** of the Open Systems Interconnection (OSI) model. It's the single point of contact for clients. Load balancer distributes inbound flows that arrive at the load balancer's front end to backend pool instances. These flows are according to configured load-balancing rules and health probes. The backend pool instances can be Azure Virtual Machines or instances in a Virtual Machine Scale Set.

## When (not) to use

1. Increase availability by distributing resources [within](https://learn.microsoft.com/en-us/azure/load-balancer/tutorial-load-balancer-standard-public-zonal-portal) and [across](https://learn.microsoft.com/en-us/azure/load-balancer/quickstart-load-balancer-standard-public-portal) zones. 
1. Load balance [internal](https://learn.microsoft.com/en-us/azure/load-balancer/quickstart-load-balancer-standard-internal-portal) and [external](https://learn.microsoft.com/en-us/azure/load-balancer/quickstart-load-balancer-standard-public-portal) traffic to **Azure virtual machines** or other services using **IP adresses**. Not suitable for use with DNS redirection (e.g. for Web Applications)
1. Load balancer provides load balancing and port forwarding for specific **TCP or UDP** protocols. Load-balancing rules and inbound NAT rules support TCP and UDP, but not other IP protocols including ICMP.
1. A load balancer rule can't span two virtual networks. All load balancer frontends and their backend instances must be in a **single virtual network**.
1. Load Balancer backend pool **can't consist of a Private Endpoint**
1. Configure [outbound connectivity](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-outbound-connections) for Azure virtual machines. But it is recommended to use [NAT gateway](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview) for outbound traffic. 


## Components

Azure Load Balancer includes a few key components. These components can be configured in your subscription through the Azure portal, Azure CLI, Azure PowerShell, Resource Manager Templates or appropriate alternatives.

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/15730637-e299-4cb7-a489-6d5d6779d1dd)

1. Frontend IP configuration - The IP address of your Azure Load Balancer. It's the point of contact for clients. These IP addresses can be either public or private IP address.
2. Backend pool - The group of virtual machines or instances in a virtual machine scale set that is serving the incoming request. To scale cost-effectively to meet high volumes of incoming traffic, computing guidelines generally recommend adding more instances to the backend pool.
3. Health probes - A health probe is used to determine the health status of the instances in the backend pool. 
4. Load Balancer inbound rules - A load balancer rule is used to define how incoming traffic is distributed to all the instances within the backend pool. A load-balancing rule maps a given frontend IP configuration and port to multiple backend IP addresses and ports. Load Balancer rules are for inbound traffic only. 
   * High Availability Ports - This rule enables a single rule to load-balance all TCP and UDP flows that arrive on all ports of an internal Standard Load Balancer.
5. Inbound NAT rules - An inbound NAT rule forwards incoming traffic sent to frontend IP address and port combination. The traffic is sent to a specific virtual machine or instance in the backend pool. Port forwarding is done by the same hash-based distribution as load balancing.
6. Outbound rules - An outbound rule configures outbound Network Address Translation (NAT) for all virtual machines or instances identified by the backend pool. This rule enables instances in the backend to communicate (outbound) to the internet or other endpoints.
7. Load balance TCP and UDP flow on **all ports simultaneously using [HA ports](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-ha-ports-overview).** The HA ports load-balancing rules help you with critical scenarios, such as **high availability** and **scale for network virtual appliances (NVAs)** inside virtual networks. The feature can also help when a large number of ports must be load-balanced.

## Scenarios

### 1. Private load balancer

An **internal (or private) load balancer** is used where private IPs are needed at the frontend only. Internal load balancers are used to load balance traffic inside a virtual network. A load balancer frontend can be accessed from an on-premises network in a hybrid scenario.

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/5b604b27-9d77-41b7-8cee-ad3aaa3ea5fc)

### 2. Public load balancer

A **public load balancer** can provide outbound connections for virtual machines (VMs) inside your virtual network. These connections are accomplished by translating their private IP addresses to public IP addresses. Public Load Balancers are used to load balance internet traffic to your VMs.

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/95a2f10d-be93-49ed-8ea7-f59643f731ac)

### 3. Mixed public and private load balancers

The load balancer can be internal (private) or external (public) type. There could be multiple frontend configurations but all of them must be the same type.
They can be use both in the scenario of balancing multi-tier applications by using both public and internal Load Balancer

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/257e7e1c-d122-480c-8102-7de8c46bad2c)

### 4. Global load balancer

Azure Standard Load Balancer supports cross-region load balancing enabling geo-redundant High Availability scenarios such as:
   * Incming traffic originating from multiple regions.
   * Instant global failover to the next optimal regional deployment.
   * Load distribution across regions to the closest Azure region with ultra-low latency.
   * Ability to scale up/down behind a single endpoint.
   * Static anycast global IP address
   * Client IP preservation
   * Build on existing load balancer solution with no learning curve



More details about cross region scenario can be found [here](https://learn.microsoft.com/en-us/azure/load-balancer/cross-region-overview)

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/0ec01904-c61d-4d60-b022-ea7124d32018)

## References

1. [Microsoft - Load Balancer product overview](https://azure.microsoft.com/en-us/products/load-balancer)
2. [Microsoft Learn - Load Balancer documentation](https://learn.microsoft.com/en-us/azure/load-balancer/)