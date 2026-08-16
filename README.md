# Docker Network Segmentation

## Overview

This project documents Docker network segmentation and multi-network container connectivity within my Raspberry Pi homelab.

The project focuses on two Docker bridge networks used by Nginx Proxy Manager and Uptime Kuma:

- `proxy`
- `uptime-kuma_default`

Uptime Kuma is attached to both networks, while Nginx Proxy Manager is attached only to the shared `proxy` network.

This configuration provides a practical example of Docker bridge networking, external Docker networks, container-to-container communication, and multi-network container attachment.

---

## Network Architecture

```text
                         Docker Host
                              |
                +-------------+-------------+
                |                           |
                v                           v
         proxy network              uptime-kuma_default
        172.19.0.0/16                  172.18.0.0/16
                |                           |
        +-------+-------+                   |
        |               |                   |
        v               v                   v
 Nginx Proxy       Uptime Kuma          Uptime Kuma
   Manager
 172.19.0.3        172.19.0.2           172.18.0.2
```

Uptime Kuma therefore has two Docker network interfaces:

```text
Uptime Kuma
├── proxy
│   └── 172.19.0.2
│
└── uptime-kuma_default
    └── 172.18.0.2
```

Nginx Proxy Manager has one Docker network interface:

```text
Nginx Proxy Manager
└── proxy
    └── 172.19.0.3
```

---

## Docker Networks

### proxy

The `proxy` network is a manually created external Docker bridge network shared between multiple Docker Compose projects.

**Network:** `proxy`

**Driver:** `bridge`

**Subnet:** `172.19.0.0/16`

**Gateway:** `172.19.0.1`

**Containers:**

| Container | IP Address |
|---|---:|
| Uptime Kuma | `172.19.0.2` |
| Nginx Proxy Manager | `172.19.0.3` |

The network is configured as an external network in both Compose projects.

This allows containers managed by separate Compose projects to communicate over the same Docker network.

---

### uptime-kuma_default

`uptime-kuma_default` is the Docker Compose default network created for the Uptime Kuma project.

**Network:** `uptime-kuma_default`

**Driver:** `bridge`

**Subnet:** `172.18.0.0/16`

**Gateway:** `172.18.0.1`

**Container:**

| Container | IP Address |
|---|---:|
| Uptime Kuma | `172.18.0.2` |

This network is created and managed by the Uptime Kuma Docker Compose project.

---

## Uptime Kuma Multi-Network Configuration

The Uptime Kuma Compose configuration explicitly attaches the container to two networks:

```yaml
networks:
  - default
  - proxy
```

The `proxy` network is defined as an external network:

```yaml
networks:
  proxy:
    external: true
```

This means Uptime Kuma participates in both its Compose-managed default network and the shared external `proxy` network.

---

## Nginx Proxy Manager Network Configuration

Nginx Proxy Manager is configured to use only the external `proxy` network:

```yaml
networks:
  - proxy

networks:
  proxy:
    external: true
```

Nginx Proxy Manager does not need to join `uptime-kuma_default` because it only needs network access to services that are intentionally exposed through the shared reverse proxy network.

---

## Why Use an External Docker Network?

Docker Compose normally creates a separate default network for each Compose project.

For example:

```text
uptime-kuma_default
```

is associated with the Uptime Kuma project.

However, Nginx Proxy Manager and Uptime Kuma are managed by separate Compose projects.

Without a shared network, containers from those projects would not automatically be able to communicate with each other using Docker's internal networking.

The external `proxy` network provides a common network between the two projects.

```text
Nginx Proxy Manager
        |
        | proxy network
        |
        v
   Uptime Kuma
```

This allows Nginx Proxy Manager to reach Uptime Kuma without requiring both containers to belong to the same Compose project.

---

## Why Does Uptime Kuma Have Two Networks?

Uptime Kuma has two network attachments because its Compose configuration includes both:

```yaml
- default
- proxy
```

The two networks serve different purposes.

### uptime-kuma_default

This is the default network associated with the Uptime Kuma Compose project.

It provides Uptime Kuma with its normal Compose-managed network.

### proxy

This is the shared external network.

It allows Uptime Kuma to communicate with Nginx Proxy Manager and other services that may later be connected to the `proxy` network.

This creates a separation between the application's normal Compose network and the shared reverse proxy network.

---

## Why Does Nginx Proxy Manager Only Need the proxy Network?

Nginx Proxy Manager functions as the reverse proxy entry point for services connected to the shared `proxy` network.

It does not need to communicate with Uptime Kuma's Compose-specific network.

Therefore, attaching Nginx Proxy Manager only to:

```text
proxy
172.19.0.0/16
```

keeps its network membership limited to the services it needs to reach.

The resulting configuration is:

```text
proxy
│
├── Nginx Proxy Manager
│   └── 172.19.0.3
│
└── Uptime Kuma
    └── 172.19.0.2
```

---

## Container Communication

Docker provides internal DNS and networking between containers attached to the same Docker network.

Because Nginx Proxy Manager and Uptime Kuma are both members of `proxy`, they can communicate over that network without relying on the Raspberry Pi's physical LAN address.

Traffic between these containers can therefore remain within Docker's networking layer.

```text
Nginx Proxy Manager
172.19.0.3
       |
       | Docker bridge network
       |
       v
Uptime Kuma
172.19.0.2
```

The `uptime-kuma_default` network is separate from the `proxy` network.

---

## Network Segmentation

The two Docker networks provide logical separation:

```text
172.19.0.0/16
      |
    proxy
      |
+-----+----------------+
|                      |
Nginx Proxy       Uptime Kuma
Manager
```

and:

```text
172.18.0.0/16
      |
uptime-kuma_default
      |
Uptime Kuma
```

A container must be attached to a Docker network to directly communicate with other containers through that network.

Uptime Kuma's membership in both networks allows it to participate in both network segments.

Nginx Proxy Manager's membership only in `proxy` limits its Docker network connectivity to the shared proxy segment.

---

## Verification

The configuration was verified directly on the Raspberry Pi using Docker commands.

### List Docker Networks

```bash
docker network ls
```

Relevant networks:

```text
proxy
uptime-kuma_default
```

### Inspect the proxy Network

```bash
docker network inspect proxy
```

Verified configuration:

```text
Subnet:  172.19.0.0/16
Gateway: 172.19.0.1
```

Containers:

```text
uptime-kuma
172.19.0.2

nginx-proxy-manager
172.19.0.3
```

### Inspect the Uptime Kuma Network

```bash
docker network inspect uptime-kuma_default
```

Verified configuration:

```text
Subnet:  172.18.0.0/16
Gateway: 172.18.0.1
```

Container:

```text
uptime-kuma
172.18.0.2
```

### Inspect Container Compose Configuration

The Uptime Kuma container is managed from:

```text
/home/pi/homelab/uptime-kuma/compose.yml
```

Nginx Proxy Manager is managed from:

```text
/home/pi/homelab/nginx-proxy-manager/docker-compose.yml
```

---

## Troubleshooting Docker Networks

Useful commands for investigating Docker network connectivity include:

```bash
docker network ls
```

```bash
docker network inspect proxy
```

```bash
docker network inspect uptime-kuma_default
```

```bash
docker inspect uptime-kuma
```

```bash
docker inspect nginx-proxy-manager
```

These commands can be used to determine:

- Which networks exist
- Which containers are attached to each network
- Container IP addresses
- Network gateways
- Docker network drivers
- Compose-managed networks
- Whether containers share a common network

---

## Skills Demonstrated

This project demonstrates practical experience with:

- Docker bridge networking
- Docker Compose
- External Docker networks
- Network segmentation
- Container IP addressing
- Multi-network containers
- Container-to-container communication
- Docker network troubleshooting
- Reverse proxy architecture
- Infrastructure documentation

---

## Key Takeaway

The important networking concept demonstrated by this project is that Docker containers can participate in multiple isolated networks simultaneously.

In this homelab:

```text
Uptime Kuma
     |
     +---- proxy ---------------- Nginx Proxy Manager
     |
     +---- uptime-kuma_default
```

The shared `proxy` network provides communication between services that need to interact with the reverse proxy, while the Compose-created `uptime-kuma_default` network remains separate.

This allows Docker networking to be designed around service relationships rather than simply placing every container on the same network.
