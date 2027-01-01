# Santiago Cloud Home Lab

A self-hosted infrastructure lab running real services the way a small organization would: DNS filtering, identity, SIEM, monitoring, source control, password management, media, file sync, and a Kubernetes cluster — all containerized, documented, and backed up.

Built to learn by operating, not by reading. Every service here solves a real problem, feeds data to another service, and is reachable from one dashboard.

---

## Architecture

![Santiago Cloud Home Lab architecture](images/architecture.svg)

<details>
<summary>Editable diagram source (Mermaid)</summary>

```mermaid
flowchart TB
    subgraph Host["MacBook — Docker Desktop"]
        direction TB
        DNS["Pi-hole<br/>DNS filtering<br/>:8080"]
        HOME["NGINX Homepage<br/>Lab front door<br/>:8081"]
        subgraph Security["Security & Identity"]
            WAZUH["Wazuh SIEM<br/>:443"]
            KEY["Keycloak<br/>Identity / SSO<br/>:8083"]
            VAULT["Vaultwarden<br/>Password manager<br/>:8082"]
        end
        subgraph Ops["Monitoring & Operations"]
            GRAF["Grafana + Prometheus<br/>Metrics<br/>:3003"]
            KUMA["Uptime Kuma<br/>Availability<br/>:3001"]
            PORT["Portainer<br/>Container management<br/>:9443"]
        end
        subgraph Apps["Applications"]
            GITEA["Gitea<br/>Source control<br/>:3002"]
            JELLY["Jellyfin<br/>Media server<br/>:8096"]
            NEXT["Nextcloud<br/>Files / calendar / contacts<br/>:8084"]
        end
        subgraph K8s["Kubernetes — k3d cluster 'santiago'"]
            direction LR
            SRV["Server node"]
            A1["Agent node 1"]
            A2["Agent node 2"]
            HEAD["Headlamp<br/>K8s dashboard<br/>:8085"]
            SRV --- A1
            SRV --- A2
        end
        BACKUP["Restic<br/>Encrypted backups"]
    end
    LAPTOP["Laptop DNS → 127.0.0.1"] --> DNS
    HOME --> Security
    HOME --> Ops
    HOME --> Apps
    HOME --> K8s
    GRAF -.->|scrapes metrics| Host
    KUMA -.->|health checks| DNS
    BACKUP -.->|snapshots| Host
```

</details>

**Design principles**

- **Local-first:** services bind to localhost by default; nothing is exposed to the internet. Access widens only for a named reason.
- **One front door:** a custom NGINX homepage with a tile per service — name, category, description, logo — so nobody has to memorize ports.
- **Verified, not just installed:** every service passed a functional test before it counted as done (blocked DNS lookup returning `0.0.0.0`, metrics query returning data, cluster nodes reporting `Ready`, backup restore checked with no errors).
- **Survives reboots:** containers run with `restart: unless-stopped` and Docker starts at sign-in.
- **Backed up:** encrypted Restic snapshots of the whole lab, verified after creation.
- **Honest state:** unfinished work is listed as unfinished (see Roadmap), not hidden.

---

## Services

### Security & Identity

| Service | Purpose | Address |
|---|---|---|
| **Pi-hole** | Network-wide DNS filtering. The laptop's Wi-Fi DNS points at it, so ads/trackers are blocked at the resolver for every app, not just the browser. | `localhost:8080/admin` |
| **Wazuh** | SIEM / XDR platform (single-node: manager, indexer, dashboard). Log analysis, file-integrity monitoring, and security event correlation. | `localhost` (HTTPS) |
| **Keycloak** | Identity and access management — SSO, OIDC/SAML, user federation. The same pattern enterprises use to centralize login. | `localhost:8083` |
| **Vaultwarden** | Self-hosted Bitwarden-compatible password manager over HTTPS with a local certificate. | `localhost:8082` |

### Monitoring & Operations

| Service | Purpose | Address |
|---|---|---|
| **Grafana + Prometheus** | Metrics collection and dashboards. Prometheus scrapes targets; Grafana visualizes them. | `localhost:3003` |
| **Uptime Kuma** | Availability monitoring with status history for lab services and external sites. | `localhost:3001` |
| **Portainer** | Container management UI — useful now for visibility, essential later when the lab spans multiple machines. | `localhost:9443` |
| **NGINX Homepage** | Custom lab dashboard ("Santiago Cloud Home Lab") linking every service with logos and descriptions. | `localhost:8081` |

### Applications

| Service | Purpose | Address |
|---|---|---|
| **Gitea** | Self-hosted Git service (private instance) for lab code and configuration. | `localhost:3002` |
| **Jellyfin** | Media server for home videos, photos, movies, and music. | `localhost:8096` |
| **Nextcloud** | File sync, calendar, and contacts with a dedicated database container. App setup in progress. | `localhost:8084` |

### Kubernetes

| Component | Detail |
|---|---|
| **k3d cluster `santiago`** | 1 server node + 2 agent nodes, all `Ready`; Traefik ingress; workloads spread across agents |
| **Headlamp** | Visual Kubernetes dashboard — nodes, pods, and workloads without living in `kubectl` |
| **Terraform** | Infrastructure as code used alongside the lab for repeatable provisioning |

---

## How It Fits Together

- **DNS path:** laptop → Pi-hole (`127.0.0.1`) → upstream resolver. Blocking verified end-to-end: known ad domains resolve to `0.0.0.0`.
- **Identity path:** Keycloak is the lab's identity provider; Vaultwarden holds the credentials everything else depends on.
- **Visibility path:** Uptime Kuma watches availability, Prometheus/Grafana watch metrics, Wazuh watches security events. Three different questions, three different tools.
- **Recovery path:** Restic encrypted backups cover the lab's data and configuration; restores are verified, not assumed.

## What This Lab Is For

1. **Operating real infrastructure** — the same categories of systems companies run (DNS, identity, SIEM, metrics, Git, backups), at a scale where I can see all of it.
2. **Security practice** — segmentation, least-privilege access, local-only binding, credential hygiene, and monitoring my own network.
3. **A bridge to OT/ICS security** — next phase adds network segmentation and industrial-protocol simulation (Modbus) with monitoring, mirroring how operational-technology networks are defended.
4. **Portfolio proof** — documented, diagrammed, and reproducible, instead of a list of tools I've merely read about.

## Roadmap

- [ ] Finish Nextcloud app setup
- [ ] Add Prometheus exporters (node-exporter, cAdvisor) so every container gets real graphs
- [ ] Enroll Wazuh agents for host-level monitoring
- [ ] Migrate the lab to a dedicated Mac mini with UPS
- [ ] pfSense firewall/router as a VM (two network interfaces) for real segmentation
- [ ] OT simulation segment (Purdue model): isolated OT network zone with a simulated PLC speaking Modbus TCP, a DMZ between IT and OT zones, a firewall boundary between IT services and the OT zone, passive monitoring (Wazuh + Zeek) watching Modbus traffic, and an OT honeypot — mirroring how plant networks are segmented and defended under NERC CIP
- [ ] Remote access over a private overlay network (no public exposure)

## Tradeoffs & Honest Notes

- **One laptop is not a datacenter.** The lab sleeps when the laptop sleeps. That's acceptable for learning and is exactly why the Mac mini migration is on the roadmap.
- **Portainer overlaps Docker Desktop** on a single host. Kept deliberately: it becomes the control plane when the lab spans machines.
- **Dashboards are only as good as their data.** Grafana shipped before its exporters, so early dashboards were sparse — a good lesson that monitoring is a data pipeline, not a pretty page.
- **Local-only is a feature.** Self-signed certificates and localhost binding are intentional; convenience access gets added deliberately, with authentication, or not at all.

---

*Part of [SantiagoCloud](https://santiagocloud.com) — built and documented by [Santiago Cervantes](https://github.com/SantiagoV6).*
