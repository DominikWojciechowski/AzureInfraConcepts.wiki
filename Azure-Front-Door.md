## Introduction

Whether you’re delivering content and files or building global apps and APIs, Azure Front Door can help you deliver higher availability, lower latency, greater scale, and more secure experiences to your users wherever they are.

Azure Front Door is Microsoft’s modern cloud Content Delivery Network (CDN) that provides fast, reliable, and secure access between your users and your applications’ static and dynamic web content across the globe. Azure Front Door delivers your content using Microsoft’s global edge network with hundreds of [global and local points of presence (PoPs)](https://learn.microsoft.com/en-us/azure/frontdoor/edge-locations-by-region) distributed around the world close to both your enterprise and consumer end users.

## Features

1. Global delivery scale using Microsoft’s network - Anycast and TCP split to improve latency for locations around the world
2. Terminate SSL offload at the edge and use integrated [certificate management](https://learn.microsoft.com/en-us/azure/frontdoor/standard-premium/how-to-configure-https-custom-domain) for private resources (using private link for premium tier)
3. Caching
4. Compression
5. Cookie based affinity
6. URL rewrite/redirect
7. Web Application Firewall (WAF)
8. Content Delivery Network (CDN) 
9. Layer 3-4 DDoS protection.
10. A few [Front Door Tiers](https://learn.microsoft.com/en-us/azure/frontdoor/front-door-cdn-comparison) for different scenarios

## When (not) to use

1. Improve latency from many locations around the world - Leverage over [118 edge locations](https://learn.microsoft.com/en-us/azure/frontdoor/edge-locations-by-region) across 100 metro cities connected to Azure using a private enterprise-grade WAN and improve latency for apps by up to 3 times.
2. Global solution, do not make sense for most of the local scenarios
3. Secure applications with SSL and WAF on edge side. The backend stay private using Private Endpoint. 

## Components

Azure Front Door includes a few key components. These components can be configured in your subscription through the Azure portal, Azure CLI, Azure PowerShell, Resource Manager Templates or appropriate alternatives.

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/bcdde72f-e03d-4873-914d-ab4be739360d)

1. Endpoints -  An [endpoint](https://learn.microsoft.com/en-us/azure/frontdoor/endpoint) is a logical grouping of one or more routes that are associated with domain names. A route contains the origin group configuration and routing rules between domains and origins. An endpoint can have one or more routes. A route can have multiple domains but only one origin group. You need to have at least one configured route in order for traffic to route between your domains and the origin group.
2. Origin groups - Target origin (backend systems) and their configuration together with health checks.
3. Domains - A domain represents a custom domain name that Azure Front Door uses to receive your application's traffic.
4. Rules - Rules for rewriting, changing
5. Security policies - Configure WAF security policies
6. Optimizations - Enable or disable delivery optimization by caching and compression

## Scenarios

### 1. Improve latency from all locations around the world

Azure Front Door has over [118 edge locations](https://learn.microsoft.com/en-us/azure/frontdoor/edge-locations-by-region) across 100 metro cities connected to Azure using a private enterprise-grade WAN and improve latency for apps by up to 3 times. Connection between user is established to the closest FrontDoor edge. The traffic from edge location to target service traverses via the Microsoft Backbone network. 

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/364da05a-0e44-4c8b-88da-a3686936c037)

The costly connections establishment is happening only between client and edge. The Microsoft network is fully secure and optimized for data transfer without unnecessary operations.

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/bd30a459-55ec-4a54-83aa-03658a20bcfc)

### 2. Public load balancer

Azure Front Door supports a lot of different types of services as origin/backend services from Azure (Storage (blob, classic, static), Cloud Service, App Service, Static Web App, API Management, Application Gateway, Public IP adress, Azure Spring Apps, Container Instances, Container Apps, Custom) but also on-premisses or other clouds by using IP address or FQDN. 

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/9831eff5-87f1-4615-b57a-69ffb9aceec9)

### 3. Private load balancer

Azure Front Door Premium can connect to your origin using Private Link. Origin service can be hosted in a virtual network or hosted as a PaaS service such as Azure Web App or Azure Storage. Private Link removes the need for your origin to be accessed publicly.

[Azure Private Link](https://learn.microsoft.com/en-us/azure/private-link/private-link-overview) enables to access Azure PaaS services and services hosted in Azure over a private endpoint in virtual network. Traffic between virtual network and the service goes over the Microsoft backbone network, eliminating exposure to the public Internet.

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/4c21dc67-979b-42e9-82f4-755cea6f8053)

## References

1. [Microsoft - Front Door product overview](https://azure.microsoft.com/en-us/products/frontdoor)
2. [Microsoft Learn - Front Door documentation](https://learn.microsoft.com/en-us/azure/frontdoor)