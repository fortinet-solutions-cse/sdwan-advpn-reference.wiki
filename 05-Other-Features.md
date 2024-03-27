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


# 4-byte ASN Support

> Jinja Orchestrator versions: 7.2+

| Variable             | Scope   | Description                                                | Values       | Default | stateful |
|----------------------|---------|------------------------------------------------------------|--------------|---------|----------|
| `short_community_as` | project | Substitute ASN in BGP communities (for 4-byte ASN regions) | e.g. '65000' | -       | yes      |

FOS supports 4-byte Autonomous System Numbers (ASNs), but it doesn't support using them in BGP communities (rfc5668). 

For this reason, a new global optional parameter `short_community_as` is introduced.
Its effect is the following:

- For regions with `as` < 65536 (2-byte ASN), this parameter is ignored. The actual ASN of the region is used in the generated BGP communities.
- For regions with `as` >= 65536 (4-byte ASN), this parameter is used in the generated BGP communities.

For example, one of the communities we generate is "SLA_OK", and its value is defined as:

```j2
edit "SLA_OK"
   config rule
      edit 1
         set set-community "{{ community_as }}:99"
      next
   end
next
```

- For a region with a 2-byte ASN = 65001, the SLA_OK community will simply have a value of "65001:99".
- For a region with a 4-byte ASN > 65536, the SLA_OK community will use the new parameter. Its default value is "65000", so that the SLA_OK 
  community will, by default, have a value of "65000:99" for such regions.


# Segmentation over Single Overlay (Multi-VRF, unified)

> Jinja Orchestrator versions: 7.4

| Variable           | Scope   | Description                                | Values                 | Default         | stateful |
|--------------------|---------|--------------------------------------------|------------------------|-----------------|----------|
| `pe_vrf`           | project | PE VRF for multi-VRF deployments           | \<int\>                | 1               | yes      |
| `vrf_leak_summary` | project | Internal subnet to use for inter-VRF links | e.g. '10.200.255.0/24' | 10.200.255.0/24 | yes      |
| `vrf_rt_as`        | project | Base ASN to use for RD/RT values           | e.g. '65000'           | 65000           | yes      |

With the introduction of the unified design flavor in the Jinja Orchestrator 7.4, the same design flavor is used for single-VRF is multi-VRF 
deployments. Most of the necessary distinctions have been already mentioned on the previous pages. Here we summarize them for convenience.
The table above also lists all the relevant optional variables that were not mentioned previously.

In order to prepare multi-VRF deployment, the following elements must be configured in the Project Template:

- One or more VRFs must be defined in the region(s), as explained on [this](02-Regions-and-Hubs-Customization#regions) page.
  The VRFs listed under the region will be used to generate MP-BGP configuration for all devices.

  - The values of MP-BGP RD/RT are using ASN 65000 by default. This can be controlled by an optional global variable listed above.

- PE VRF is set to 1 by default. This can be controlled by an optional global variable listed above. 

- CE VRFs must be assigned to the LAN interfaces in the device profiles, using the `vrf` parameter. Any interface without an explicit VRF 
  value will be assigned to the PE VRF.

- CE VRFs for which Internet access is required must be configured with `allow_dia` parameter (in reality, the configuration is per interface, 
  although the effect is for the entire CE VRF).

  - There is a default internal subnet which is used by default for all inter-VRF links. It can be overriden by an optional global variable listed above.

If a region does not contain any VRFs, it is considered to be a single-VRF deployment. As a result, multi-VRF encapsulation is not enabled on the 
IPSEC tunnels, MP-BGP configuration is not generated, inter-VRF links are not created and all the interfaces without an explicit VRF value are 
assigned to VRF=0.

Note that reconfiguration between single-VRF and multi-VRF deployment cannot be fully supported at the moment, if Internet access is provided to 
CE VRFs. This is because the Jinja Orchestrator currently cannot delete the inter-VRF links (note that the `allow_dia` parameter is not stateful, 
as shown on [this](03-Underlay-Customization#vrfs) page).

# Stateful Enforcement

> Jinja Orchestrator versions: 7.4

| Variable          | Scope                       | Description                                         | Values       | Default | stateful |
|-------------------|-----------------------------|-----------------------------------------------------|--------------|---------|----------|
| `strict_peering`  | project or profiles.options | Allow purging BGP neighbors and neighbor-groups     | true / false | true    | yes      |
| `strict_pbr`      | project or profiles.options | Allow purging policy routes (PBR)                   | true / false | true    | yes      |
| `strict_firewall` | project or profiles.options | Allow purging Firewall Policies (offline rendering) | true / false | true    | yes      |
| `force_cleanup`   | project or profiles.options | Allow deleting static routes and BGP networks       | true / false | false   | yes      |

With the introduction of the "stateful variable" concept, the Jinja Orchestrator attempts to _reconfigure_ devices, bringing them to the new 
state. This means not only _adding_ the configuration, but also trying to _cleanup_ the configuration which is no longer needed or even unwanted.

However, this is not always safe, due to the limited visibility of the Jinja rendering engine. 

The variables listed here help limiting the degree of automatic cleaning that the Jinja Orchestrator can "afford". The default values should be 
good for standard deployments. 

All the listed variables can be configured globally (on the project level) and overriden per profile, using the `options` structure.
For example:

```j2
{% set strict_peering = true %}

{% set profiles = {
    'MyBranch': {
      'options': {
         'strict_peering': false,
      }
      'interfaces': [
         # ...
      ]
    }     
  }
%}
```
