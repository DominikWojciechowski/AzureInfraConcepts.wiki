## Introduction

Azure Application Gateway is a web traffic (OSI layer 7) load balancer that enables you to manage traffic to your web applications. Traditional load balancers operate at the transport layer (OSI layer 4 - TCP and UDP) and route traffic based on source IP address and port, to a destination IP address and port.

Application Gateway can make routing decisions based on additional attributes of an HTTP request, for example URI path or host headers. For example, you can route traffic based on the incoming URL. So if /images is in the incoming URL, you can route traffic to a specific set of servers (known as a pool) configured for images. If /video is in the URL, that traffic is routed to another pool that's optimized for videos.

## Features

1. Web Application Firewall
1. Secure Sockets Layer (SSL/TLS) termination
1. Autoscaling
1. Zone redundancy
1. Ingress Controller for AKS
1. Static VIP
1. URL-based routing
1. Redirection
1. Rewrite HTTP headers and URL
1. Session affinity
1. Websocket and HTTP/2 traffic
1. Connection draining
1. Custom error pages
1. Multiple-site hosting

Reference: [Azure Application Gateway features](https://learn.microsoft.com/en-us/azure/application-gateway/features)

## When (not) to use

1. Regional - use only for workloads in one region.
1. Designed for web applications (based on HTTP/HTTPs/HTTP2 protocols). Not recommended to use for others workloads such as databases, FTPs, etc.
1. Multiple components for traffic management based on rules (URL based routing, multiple-site hostin, redirection, rewrite).
1. Session affinity to make sure subsequent traffic from a user session to the same server for processing. This is important in cases where session state is saved locally on the server for a user session.
1. Secure Sockets Layer (SSL/TLS) termination on frontend. Backend applications do not need be encrypted. 
1. Build in Web Application Firewall (WAF).
1. Each tier has different requirements related to IP addresses (public vs private)

     |                   |   Standard  | Standard V2 |     WAF     |    WAF V2   |
     | ----------------- | ----------- | ----------- | ----------- | ----------- |
     | Public            |     YES     |     YES     |     YES     |     YES     | 
     | Private           |     YES     |     NO      |     YES     |     NO      |
     | Private & Public  |     YES     |     YES     |     YES     |     YES     |

   - Standard / WAF       - Public _OR_ Private _OR_ Both
   - Standard V2 / WAF 2  - Public _OR_ Both

   Reference: [Comparision between v1 SKU and v2 SKU](https://learn.microsoft.com/en-us/azure/application-gateway/overview-v2#feature-comparison-between-v1-sku-and-v2-sku)
1. Optimized ingress controller for Azure Kubernetes Services (AKS) with Application Gateway Ingress Controller (AGIC).
1. Connection draining - Connection draining helps you achieve graceful removal of backend pool members during planned service updates or problems with backend health. Once enabled, the application gateway ensures all deregistering instances of a backend pool don't receive any new requests while allowing existing requests to complete within a configured time limit. 

## Components

Azure Application Gateway includes a few key components. These components can be configured in your subscription through the Azure portal, Azure CLI, Azure PowerShell, Resource Manager Templates or appropriate alternatives.

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/88d342a1-0016-49c8-a7e2-312089f3f671)

1. Frontend IP configuration - The IP address of your Application Gateway. It's the point of contact for clients. These IP addresses must be public and private IP address as optional.
2. Backend pool - The group of virtual machines, instances in a virtual machine scale set, Web Applications or other services configured by IP address or FQDN that is serving the incoming request. 
3. Rules - A application gateway rule is used to define how incoming traffic is distributed to all the instances within the backend pool. A load-balancing rule maps a given frontend IP configuration and listener to backend pool.
4. Listener - A listener is a logical entity that checks for incoming connection requests by using the port, protocol, host, and IP address. When you configure the listener, you must enter values for these that match the corresponding values in the incoming request on the gateway.
5. Backend setting - Configuration for connection between listener and backend pool.
6. Health probes - A health probe is used to determine the health status of the instances in the backend pool.
7. SSL settings - SSL policies used by listners for TLS/SSL connections.
8. Rewrites - A rewrite rules are usied to translate URLs, query string parameters as well as modify request and response headers. It also allows to add conditions to ensure that the URL or the specified headers are rewritten only when certain conditions are met. 
9. WAF - Web Application Firewall - Azure Web Application Firewall (WAF) on Azure Application Gateway provides centralized protection of web applications from common exploits and vulnerabilities. Web applications are increasingly targeted by malicious attacks that exploit commonly known vulnerabilities. SQL injection and cross-site scripting are among the most common attacks.

## Scenarios

### 1. Private load balancer

To use Application Gateway as an internal load balancer for web traffic you can use **Standard** tiers (Standard, WAF)

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/df4ff9c6-0a90-4545-a3c9-d5502471bf3e)

For V2 tiers (Standard V2, WAF V2) you cannot use only private IP. For this tier public IP is required. Additionally, there could be a private IP added but it is optional.
However, you can achieve the same result by blocking all inbound traffic from public in NSG - [Link to details](https://learn.microsoft.com/en-us/azure/application-gateway/application-gateway-faq#how-do-i-use-application-gateway-v2-with-only-a-private-frontend-ip-address)

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/e40732f9-a71c-43fa-ad0f-30e94bf2c1f9)

### 2. Public load balancer

The Application Gateway must have by default minimum one public IP address (for V2 tiers). The traffic is exposed by public IP address as a frontend layer. There could be only one public IP address.

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/63ff427e-e380-48a8-a10e-ee6657e9c1d8)

### 3. Mixed public and private load balancers - multi-tier

In this kind of scenarios it does not make sense very often to use Application Gateway many times. The better solution is to use Application Gateway for the public traffic which is exposed to external world. For internal workloads Azure Load Balancer is better solution.

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/0c43fdea-f145-4e90-82cb-c656d6fed6df)

### 4. Mixed public and private load balancers - single-tier

For mixed scenarios where the same workload is used by both internal and external consumer it is possible to use the same instance of Application Gateway. Application Gateway can have one private and one public IP address configured

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/728acd49-ceb0-43f2-b388-7edf7416c68f)

### 5. Secure Sockets Layer (SSL/TLS) termination

Application gateway supports SSL/TLS termination at the gateway, after which traffic typically flows unencrypted to the backend servers. This feature allows web servers to be unburdened from costly encryption and decryption overhead. But sometimes unencrypted communication to the servers isn't an acceptable option. This can be because of security requirements, compliance requirements, or the application may only accept a secure connection. For these applications, application gateway supports end to end SSL/TLS encryption.

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/2d2d3363-356c-4086-9c9b-2de7b2b37346)

### 6. Application Gateway as AKS ingress controller

The Application Gateway Ingress Controller (AGIC) is a Kubernetes application, which makes it possible for [Azure Kubernetes Service (AKS)](https://azure.microsoft.com/services/kubernetes-service/) customers to leverage Azure's native [Application Gateway](https://azure.microsoft.com/services/application-gateway/) L7 load-balancer to expose cloud software to the Internet. AGIC monitors the Kubernetes cluster it's hosted on and continuously updates an Application Gateway, so that selected services are exposed to the Internet.

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/86f9664e-b055-44c4-8efc-4184201766f5)

Reference: [What is Application Gateway Ingress Controller?](https://learn.microsoft.com/en-us/azure/application-gateway/ingress-controller-overview)

### 7. Global load balancing

The Application Gateway does NOT support by default balancing the workloads between multiple regions. For this kind of scenarios it is better to use Azure Front Door or Azure Traffic Manager (together with Application Gateway for better security).
However, because Application Gateway can be configured with IP address or FQDN, there is an option to load balance the traffic around the world using public access points. 

### 8. Outbound traffic

Outbound traffic is not supported by Application Gateway. 

### 9. Host multiple sites by separated DNS addresses

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/385695e4-1c9e-4174-a8e1-9c35728cec59)

You can use the Azure portal to configure the [hosting of multiple web sites](https://learn.microsoft.com/en-us/azure/application-gateway/multiple-site-overview) when you create an [application gateway](https://learn.microsoft.com/en-us/azure/application-gateway/overview). 

### 10. Host multiple sites by route URL

You can use the the same Application Gateway instance and same DNS adress to configure multiple [URL path-based routing rules](https://learn.microsoft.com/en-us/azure/application-gateway/url-route-overview). It allows to have one site url for multiple sub-sites. 

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/d056bc97-f394-4597-9e52-f15c92e1ed4e)

### 11. Redirect web traffic

Application Gateway allows to redirect the traffic to another listener or external site.

## References

1. [Microsoft - Application Gateway product overview](https://azure.microsoft.com/en-us/products/application-gateway)
2. [Microsoft Learn - Application Gateway documentation](https://learn.microsoft.com/en-us/azure/application-gateway)