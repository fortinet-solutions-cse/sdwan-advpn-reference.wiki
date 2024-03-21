# Automatic System Zone Creation

> Jinja Orchestrator versions: 7.2+

Multiple System Zones are created by default, in order to simplify generic
Firewall Policy creation. This zone creation is optional, and for each zone
there is a default name that can be changed.

| Variable               | Scope   | Description                          | Values       | Default | stateful |
|------------------------|---------|--------------------------------------|--------------|---------|----------|
| `create_lan_zone`      | project | Create a zone for LAN interfaces     | true / false | true    | no       |
| `create_hub2hub_zone`  | project | Create a zone for Hub-to-Hub tunnels | true / false | true    | no       |
| `create_vrf_leak_zone` | project | Create a zone for VRF links          | true / false | true    | no       |

| Variable          | Scope   | Description                              | Values | Default         | stateful |
|-------------------|---------|------------------------------------------|--------|-----------------|----------|
| `lan_zone`        | project | Name of the zone for LAN interfaces      | <str>  | lan_zone        | yes      |
| `hub2hub_zone`    | project | Name of the zone for Hub-to-Hub tunnels  | <str>  | hub2hub_overlay | yes      |
| `vrf_leak_zone`   | project | Name of the zone for VRF links (CE side) | <str>  | vrfs_leak_zone  | yes      |
| `pevrf_leak_zone` | project | Name of the zone for VRF links (PE side) | <str>  | pevrf_leak_zone | yes      |


