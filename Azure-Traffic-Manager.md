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

## Components

## Scenarios


## References

1. [Microsoft - Traffic Manager product overview](https://azure.microsoft.com/en-us/products/traffic-manager)
2. [Microsoft Learn - Traffic Manager documentation](https://learn.microsoft.com/en-us/azure/traffic-manager)