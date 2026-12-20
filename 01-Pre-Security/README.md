# Pre Security

**TryHackMe learning path · Completed**

## How a browser reaches a website

For a typical HTTPS request over TCP, the browser resolves the hostname, connects to the server, negotiates TLS and sends an HTTP request. Each step answers a different troubleshooting question.

| Observation | What to check next |
|---|---|
| The hostname cannot be resolved | Check the spelling and DNS configuration. |
| The name resolves but the connection times out | Check routing, firewall rules and service availability. |
| The browser displays a certificate warning | Check the hostname, certificate validity and system clock. |
| The server responds with HTTP 403 | Review application permissions and access policies. |

## Applying this to a server audit

A local listening socket tells me where a service accepts connections. Firewall rules and the virtual network configuration also affect which clients can reach it. In my [Ubuntu Server audit](https://github.com/Obiusly/IT-Infrastructure-Labs/tree/main/05-Security-Auditing/Ubuntu-Server), I recorded UFW as inactive. That observation alone cannot establish internet exposure.

[Back to portfolio](../README.md)
