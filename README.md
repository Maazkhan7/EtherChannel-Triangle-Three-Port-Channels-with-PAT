<div align="center">

# EtherChannel Triangle: Three Port-Channels and PAT

![Lab](https://img.shields.io/badge/Lab-Cisco%20Packet%20Tracer-0A66C2)
![Level](https://img.shields.io/badge/Level-CCNA-1f6feb)
![Topic](https://img.shields.io/badge/Topic-ETHERCHANNEL-2ea44f)

</div>

---

## Overview

Three switches form a triangle, and every side is an EtherChannel. The design has link redundancy and switch-path redundancy at the same time.

| Item | Detail |
|---|---|
| **Lab date** | 9 March 2026 |
| **Port-channels** | Channel-group 1, 2 and 3 |
| **VLANs** | 10, 20 and 30 (192.168.1.0 to 192.168.3.0) |
| **Edge** | R-1 with PAT overload, outside Fa0/1 |
| **Web server** | 1.1.1.2 |

## Topology

<p align="center">
  <img src="topology.png" alt="Topology" width="900">
</p>

## Verification

### PAT translations

Ping and web sessions of 192.168.1.36 translated to 1.1.1.1.

![PAT translations](01-pat-translations.png)

### NAT statistics

2 dynamic extended translations, three inside subinterfaces.

![NAT statistics](02-nat-statistics.png)

### Ping VLAN and server

Ping to VLAN 20 and to the web server.

![Ping VLAN and server](03-ping-vlan-and-server.png)

### Web page

The web page opened through PAT.

![Web page](04-web-page.png)

### SSH user1

SSH to R-1.

![SSH user1](05-ssh-user1.png)

### SSH user2

Two SSH users.

![SSH user2](06-ssh-user2.png)

## Key Takeaways

- A channel protects against a cable failure, the triangle protects against losing a whole path.
- Spanning tree still blocks one side of the triangle, and it blocks the whole bundle.
- All ports in a channel need the same speed, duplex and trunk settings.

## Files

| File | Description |
|---|---|
| `EtherChannel-Triangle-Three-Port-Channels-with-PAT.pkt` | Packet Tracer lab file |
| `topology.png` | Network diagram |
| `01-pat-translations.png` to `06-ssh-user2.png` | Verification screenshots |

*Lab completed on 9 March 2026. Uploaded to GitHub in December 2026.*

---

<div align="center">

**Maaz Khan** · CCNA-Certified Network & NOC Engineer

[Portfolio](https://maazkhan7.github.io) · [More labs](https://github.com/Maazkhan7?tab=repositories)

</div>
