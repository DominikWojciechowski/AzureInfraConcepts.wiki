## Introduction

Azure Load Balancer operates at **layer 4** of the Open Systems Interconnection (OSI) model. It's the single point of contact for clients. Load balancer distributes inbound flows that arrive at the load balancer's front end to backend pool instances. These flows are according to configured load-balancing rules and health probes. The backend pool instances can be Azure Virtual Machines or instances in a Virtual Machine Scale Set.

## Features

1. Load balance [internal](https://learn.microsoft.com/en-us/azure/load-balancer/quickstart-load-balancer-standard-internal-portal) and [external](https://learn.microsoft.com/en-us/azure/load-balancer/quickstart-load-balancer-standard-public-portal) traffic to Azure virtual machines.
1. Increase availability by distributing resources [within](https://learn.microsoft.com/en-us/azure/load-balancer/tutorial-load-balancer-standard-public-zonal-portal) and [across](https://learn.microsoft.com/en-us/azure/load-balancer/quickstart-load-balancer-standard-public-portal) zones.
1. Load balance regional and global workloads
1. Gateway Load Balancer - designed for NVAs
1. HA ports - for high performance by enabling all TCP and UDP flows on all ports simultaneously
1. Secure by default - built on the zero trust network security model
1. Configure [outbound connectivity](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-outbound-connections) for Azure virtual machines.
1. Employ [port forwarding](https://learn.microsoft.com/en-us/azure/load-balancer/tutorial-load-balancer-port-forwarding-portal) to access virtual machines in a virtual network by public IP address and port.

## When (not) to use

1. Increase availability by distributing resources [within](https://learn.microsoft.com/en-us/azure/load-balancer/tutorial-load-balancer-standard-public-zonal-portal) and [across](https://learn.microsoft.com/en-us/azure/load-balancer/quickstart-load-balancer-standard-public-portal) zones. 
1. Load balance [internal](https://learn.microsoft.com/en-us/azure/load-balancer/quickstart-load-balancer-standard-internal-portal) and [external](https://learn.microsoft.com/en-us/azure/load-balancer/quickstart-load-balancer-standard-public-portal) traffic to **Azure virtual machines** or other services using **IP addresses**. Not suitable for use with DNS redirection (e.g. for Web Applications)
1. Load balancer provides load balancing and port forwarding for specific **TCP or UDP** protocols. Load-balancing rules and inbound NAT rules support TCP and UDP, but not other IP protocols including ICMP.
1. A load balancer rule can't span two virtual networks. All load balancer frontends and their backend instances must be in a **single virtual network**.
1. Load Balancer backend pool **can't consist of a Private Endpoint**
1. Configure [outbound connectivity](https://learn.microsoft.com/en-us/azure/load-balancer/load-balancer-outbound-connections) for Azure virtual machines. But it is recommended to use [NAT gateway](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview) for outbound traffic. 
1. One Virtual Machine (NIC) can have only one internal and one external backend pool (one internal and one external load balancer)
1. Session persistence is based on IP and protocol (possible options are: None, Client IP, Client IP and Protocol)

## Components

Azure Load Balancer includes a few key components. These components can be configured in your subscription through the Azure portal, Azure CLI, Azure PowerShell, Resource Manager Templates or appropriate alternatives.

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/4f699594-d311-48eb-a810-999e468feabf)

1. Frontend IP configuration - The IP address of your Azure Load Balancer. It's the point of contact for clients. These IP addresses can be either public or private IP address.
2. Backend pool - The group of virtual machines or instances in a virtual machine scale set that is serving the incoming request. To scale cost-effectively to meet high volumes of incoming traffic, computing guidelines generally recommend adding more instances to the backend pool.
3. Health probes - A health probe is used to determine the health status of the instances in the backend pool. 
4. Load Balancer inbound rules - A load balancer rule is used to define how incoming traffic is distributed to all the instances within the backend pool. A load-balancing rule maps a given frontend IP configuration and port to multiple backend IP addresses and ports. Load Balancer rules are for inbound traffic only. 
   * High Availability Ports - This rule enables a single rule to load-balance all TCP and UDP flows that arrive on all ports of an internal Standard Load Balancer. 
5. Inbound NAT rules - An inbound NAT rule forwards incoming traffic sent to frontend IP address and port combination. The traffic is sent to a specific virtual machine or instance in the backend pool. Port forwarding is done by the same hash-based distribution as load balancing.
6. Outbound rules - An outbound rule configures outbound Network Address Translation (NAT) for all virtual machines or instances identified by the backend pool. This rule enables instances in the backend to communicate (outbound) to the internet or other endpoints.

## Scenarios

### 1. Private load balancer

An **internal (or private) load balancer** is used where private IPs are needed at the frontend only. Internal load balancers are used to load balance traffic inside a virtual network. A load balancer frontend can be accessed from an on-premises network in a hybrid scenario.

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/d6eafe84-a10e-4eef-a453-c2013f930333)

### 2. Public load balancer

A **public load balancer** can provide outbound connections for virtual machines (VMs) inside your virtual network. These connections are accomplished by translating their private IP addresses to public IP addresses. Public Load Balancers are used to load balance internet traffic to your VMs.

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/dd738f2f-1bd7-4066-aadd-67d96f5f7005)

### 3. Mixed public and private load balancers - multi-tier

The load balancer can be internal (private) or external (public) type. There could be multiple frontend configurations but all of them must be the same type.
Both together can be used in a multi-tier application balancing scenario, using both public and internal Load Balancers operating on different layers:

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/b0f1d990-a56d-4f2f-b3ed-d6652427b97f)

### 4. Mixed public and private load balancers - single-tier

It is possible to use both types of load balancers for one application. In such a case, external and internal traffic to the same application can be managed by another instance of the load balancer. This allows for a more flexible configuration using other configurations and rules. The limitation is that a Virtual Machine can have a one private and one public load balancer connected (as it can be part of one internal and one external backend pool).

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/ca8a26bd-af10-44e4-8d84-05ec22995f1e)

### 5. Global load balancer

Azure Standard Load Balancer supports cross-region load balancing enabling geo-redundant High Availability scenarios such as:
   * Incming traffic originating from multiple regions.
   * Instant global failover to the next optimal regional deployment.
   * Load distribution across regions to the closest Azure region with ultra-low latency.
   * Ability to scale up/down behind a single endpoint.
   * Static anycast global IP address
   * Client IP preservation
   * Build on existing load balancer solution with no learning curve

More details about cross region scenario can be found [here](https://learn.microsoft.com/en-us/azure/load-balancer/cross-region-overview)

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/c3391676-b95c-43dd-b2a2-3da7a2b3a6ee)

### 6. Gateway

Gateway Load Balancer is a SKU of the Azure Load Balancer portfolio catered for high performance and high availability scenarios with third-party Network Virtual Appliances (NVAs). With the capabilities of Gateway Load Balancer, you can easily deploy, scale, and manage NVAs.

You can insert appliances transparently for different kinds of scenarios such as:

* Firewalls
* Advanced packet analytics
* Intrusion detection and prevention systems
* Traffic mirroring
* DDoS protection
* Custom appliances

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/726c9d55-31b3-42a5-814c-17210b2182be)

### 7. Outbound trafic

In a situation where we only use internal traffic, but when our workloads must connect to external systems via internet, we need a public IP address that will be visible to external services. This can be achieved by creating a public load balancer with a public IP address and configured outbound rules.

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/135aca9f-cb44-47e0-9fd7-2f83334f699b)

An alternative is to use [NAT gateway](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview) for outbound traffic

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/3a8629f3-2c9f-4ee0-b4de-447da532ecb3)

## References

1. [Microsoft - Load Balancer product overview](https://azure.microsoft.com/en-us/products/load-balancer)
2. [Microsoft Learn - Load Balancer documentation](https://learn.microsoft.com/en-us/azure/load-balancer)