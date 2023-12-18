
## Comparision

<table>
    <thead>
        <tr>
            <th></th>
            <th>Load Balancer</th>
            <th>Application Gateway</th>
            <th>Front Door</th>
            <th>Traffic Manager</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td></td>
            <td>Balance inbound and outbound connections and requests to your applications or server endpoints.</td>
            <td>Optimize delivery from application server farms while increasing application security with web application firewall.</td>
            <td>Scalable, security-enhanced delivery point for global, micro service-based web applications.</td>
            <td>Distribute traffic optimally to services across global Azure regions, while providing high availability and responsiveness.</td>
        </tr>
        <tr>
            <td>Scope</td>
            <td>Private / Global</td>
            <td>Private</td>
            <td>Global</td>
            <td>Global</td>
        </tr>
        <tr>
            <td>Operating model</td>
            <td>OSI Layer 4 - Transport (TCP/UDP)</td>
            <td>OSI Layer 7 - Application (HTTP(s)/FTP/...)</td>
            <td>OSI Layer 7 - Application (HTTP(s)/FTP/...)</td>
            <td>DNS Based</td>
        </tr>
        <tr>
            <td>Supported protocols</td>
            <td>TCP, UDP</td>
            <td>HTTP, HTTPS, HTTP2</td>
            <td>HTTP, HTTPS, HTTP2</td>
            <td>Any (DNS resolution)</td>
        </tr>
        <tr>
            <td>Routing policies</td>
            <td>Hash Based</td>
            <td>Round robin</td>
            <td>Latency, priority, round robin, weighted round robin</td>
            <td>Geographical, latency, weighted, priority, subnet, multi-value</td>
        </tr>
        <tr>
            <td>Supported environments</td>
            <td>Azure</td>
            <td>Azure, non-Azure cloud, on prem</td>
            <td>Azure, non-Azure cloud, on prem</td>
            <td>Azure, non-Azure cloud, on prem</td>
        </tr>
        <tr>
            <td>Session affinity</td>
            <td>YES (None, Client IP, Client IP & Protocol)</td>
            <td>YES</td>
            <td>YES</td>
            <td> - </td>
        </tr>
        <tr>
            <td>TLS offloading</td>
            <td> - </td>
            <td>YES</td>
            <td>YES</td>
            <td> - </td>
        </tr>
        <tr>
            <td>Security</td>
            <td>NSG</td>
            <td>NSG, WAF</td>
            <td>WAF</td>
            <td> - </td>
        </tr>
        <tr>
            <td>Host and path based load balancing</td>
            <td> - </td>
            <td>YES</td>
            <td>YES</td>
            <td> - </td>
        </tr>
        <tr>
            <td>Connection draining - Gracefully remove backend pool members during planned service updates.</td>
            <td> - </td>
            <td>YES</td>
            <td> - </td>
            <td> - </td>
        </tr>
       <tr>
            <td>Dynamic Site Acceleration (DSA)</td>
            <td> - </td>
            <td> - </td>
            <td>YES</td>
            <td> - </td>
        </tr>
        <tr>
            <td>Caching and compression</td>
            <td> - </td>
            <td> - </td>
            <td>YES</td>
            <td> - </td>
        </tr>
    </tbody>
</table>

## All Load Balancers on one diagram - How to combine them

Below diagram shows possible options of combining all load balancer services available in Azure:

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/f0cecc8f-6b8a-4b0a-9ee8-fd8e5f8242db)

However, it is not recommended to use all of them in most of the systems. Depends on the business case you have to select the one or more fit for purpose. The below diagram will help you to make a right decision:

![image](https://github.com/DominikWojciechowski/AzureInfraConcepts/assets/98696373/6338ec2f-4bec-4d28-b5db-d4d5b6207f61)

> Reference: [Load-balancing options](https://learn.microsoft.com/en-us/azure/architecture/guide/technology-choices/load-balancing-overview)

## References

<table>
    <thead>
        <tr>
            <th></th>
            <th>Load Balancer</th>
            <th>Application Gateway</th>
            <th>Front Door</th>
            <th>Traffic Manager</th>
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Notes</td>
            <td><a href="https://github.com/DominikWojciechowski/AzureInfraConcepts/wiki/Azure-Load-Balancer">Azure Load Balancer</a></td>
            <td><a href="https://github.com/DominikWojciechowski/AzureInfraConcepts/wiki/Azure-Application-Gateway">Azure Application Gateway</a></td>
            <td><a href="https://github.com/DominikWojciechowski/AzureInfraConcepts/wiki/Azure-Front-Door">Azure Front Door</a></td>
            <td><a href="https://github.com/DominikWojciechowski/AzureInfraConcepts/wiki/Azure-Traffic-Manager">Azure Traffic Manager</a></td>
        </tr>
        <tr>
            <td>Labs</td>
            <td> - </td>
            <td> - </td>
            <td> - </td>
            <td> - </td>
        </tr>
    </tbody>
</table>