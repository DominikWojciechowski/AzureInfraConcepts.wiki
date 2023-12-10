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

1. Each tier has different requirements related to IP adresses (public vs private)

     |                   |   Standard  | Standard V2 |     WAF     |    WAF V2   |
     | ----------------- | ----------- | ----------- | ----------- | ----------- |
     | Public            |     YES     |     YES     |     YES     |     YES     | 
     | Private           |     YES     |     NO      |     YES     |     NO      |
     | Private & Public  |     YES     |     YES     |     YES     |     YES     |

   - Standard / WAF       - Public _OR_ Private _OR_ Both
   - Standard V2 / WAF 2  - Public _OR_ Both

   Reference: [Comparision between v1 SKU and v2 SKU](https://learn.microsoft.com/en-us/azure/application-gateway/overview-v2#feature-comparison-between-v1-sku-and-v2-sku)

## Components

## Scenarios

### 1. Private load balancer

To use Application Gateway as an internal load balancer for web traffic you can use **Standard** tiers (Standard, WAF)

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/9a4ea06f-f0a8-4e5c-b016-75ac06a0334c)

For V2 tiers (Standard V2, WAF V2) you cannot use only private IP. For this tier public IP is required. Additionally, there could be a private IP added but it is optional.
However, you can achieve the same result by blocking all inbound traffic from public in NSG - [Link to details](https://learn.microsoft.com/en-us/azure/application-gateway/application-gateway-faq#how-do-i-use-application-gateway-v2-with-only-a-private-frontend-ip-address)

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/23c05b25-8ba0-4fb6-9795-94a4c24cc520)

### 1. Secure Sockets Layer (SSL/TLS) termination

Application gateway supports SSL/TLS termination at the gateway, after which traffic typically flows unencrypted to the backend servers. This feature allows web servers to be unburdened from costly encryption and decryption overhead. But sometimes unencrypted communication to the servers isn't an acceptable option. This can be because of security requirements, compliance requirements, or the application may only accept a secure connection. For these applications, application gateway supports end to end SSL/TLS encryption.

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/43fcb2ae-0764-4090-b7a0-1e5f15a954b6)

## References

1. [Microsoft - Application Gateway product overview](https://azure.microsoft.com/en-us/products/application-gateway)
2. [Microsoft Learn - Application Gateway documentation](https://learn.microsoft.com/en-us/azure/application-gateway)