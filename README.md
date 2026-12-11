# Homelab

The infrastructure I run at home on Proxmox VE. I use it for two things: self-hosted services I rely on every day, and an isolated environment where I practise security by attacking vulnerable machines and checking what my SIEM detects.

## Overview

- Proxmox VE as hypervisor, with virtual machines and LXC containers
- Home network segmented into VLANs, with firewall rules between the zones
- Published services reachable only through a reverse proxy with TLS and two-factor authentication
- Intrusion detection with CrowdSec, log collection with Wazuh, monitoring with Prometheus and Grafana

## Hardware

The whole lab runs on a single repurposed desktop PC:

| Component | Model |
|---|---|
| CPU | Intel Core i7-4790 (4 cores, 8 threads) |
| RAM | 12 GB DDR3 |
| GPU | NVIDIA GeForce GTX 960 |

With 12 GB of RAM I have to choose what runs at the same time: services run in lightweight LXC containers, and the heavier lab VMs are started only when I need them.

## Architecture

```mermaid
flowchart LR
    internet((Internet)) --> npm

    subgraph services["Servers and services"]
        npm["Nginx Proxy Manager<br/>wildcard TLS"] --> authelia["Authelia<br/>2FA"]
        authelia --> apps["Vaultwarden<br/>Jellyfin, Plex"]
        crowdsec["CrowdSec"] -. blocks malicious IPs .-> npm
        adguard["AdGuard Home<br/>DNS"]
        monitoring["Prometheus + Grafana"]
        wazuh["Wazuh manager"]
    end

    subgraph home["Home devices"]
        clients["PCs, phones, TV"]
    end

    subgraph lab["Security lab (isolated)"]
        win["Windows endpoints<br/>Sysmon + Wazuh agent"]
        targets["Vulnerable targets"]
        attacker["Attack machine"]
    end

    clients --> adguard
    clients --> npm
    win -- logs --> wazuh
    attacker --> targets
    attacker --> win
```

## Network zones

| Zone | Purpose |
|---|---|
| Home devices | Personal computers, phones and TV |
| Servers and services | Self-hosted services, monitoring and the SIEM |
| Security lab | Windows endpoints, vulnerable targets and attack machines, isolated from the other two zones |

The firewall rules between the VLANs keep the security lab separated from home devices and from the servers, so nothing I run during an exercise can reach the rest of the network.

## Services

| Service | Purpose |
|---|---|
| Nginx Proxy Manager | Reverse proxy and single entry point for published services, with a wildcard TLS certificate |
| Authelia | Two-factor authentication in front of the published services |
| CrowdSec | Detects malicious behaviour against the exposed services, such as brute force and scans, and blocks the source IP |
| Vaultwarden | Self-hosted password manager, compatible with Bitwarden clients |
| AdGuard Home | DNS server for the home network, with ad and tracker blocking |
| Jellyfin and Plex | Media servers for streaming personal media to home devices |
| Prometheus and Grafana | Metrics and dashboards for the hosts and the services |
| Wazuh | SIEM for the security lab, collecting Windows event logs and Sysmon telemetry |

## Security choices

- Published services are reachable only through the reverse proxy, which handles TLS for every service.
- Authelia asks for a second factor before giving access to any published service.
- CrowdSec watches the exposed services and blocks the IPs that attack them.
- SSH accepts keys only, password authentication is disabled.
- The security lab lives in its own VLAN and cannot reach home devices or servers.
- Backups run automatically, and I take a snapshot before every change so I can roll back.
- I regularly review the logs and the list of services exposed to the internet.

## Security testing

The lab zone is where I simulate attacks against Windows endpoints and check whether Wazuh raises an alert. When it does not, I look for the reason and tune the detection rule. During these tests I also found and fixed insecure permissions on Windows services.

## Next steps

- Sanitized Docker Compose files for each service, with an `.env.example` instead of real secrets
- Runbooks for backup and restore of Vaultwarden and for Proxmox updates
- Screenshots of the Grafana and CrowdSec dashboards
