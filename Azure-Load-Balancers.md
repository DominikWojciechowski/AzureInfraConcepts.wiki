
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