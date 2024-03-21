In this Wiki we document currently supported options and features.  
Use the navigation pane at the right or click on the individual features in the list below to get more details.
 
# Supported Features

## Scope of configuration

- Native support of heterogenous deployments (sites with different connectivity)
- Underlay interfaces and general device settings
- Overlay tunnels (within and between regions)
- Overlay routing (within and between regions)
- [Optional] SD-WAN configuration (recommended only when using without FortiManager)
- [Optional] Firewall Policies (recommended only when using without FortiManager)

## Underlay options

- DHCP and static IP
- VLAN tagging
- PPPoE support
- Bridging (built-in hardware switches, incl. virtual-switch-vlan support)
- FEX support
- FortiLink (SD-Branch) support
- DHCP Server for LAN clients
- DHCP Relay for LAN clients
- Underlay Loopback (dedicated source IP for all local-out traffic, e.g. routable public IP or provider-independent IP)

## Supported overlay network designs

- [Dynamic BGP on Loopback (unified), 7.4+](04-Overlay-Customization#dynamic-bgp-on-loopback-unified)
  - RR-based and RR-less ADVPN support
  - ADVPN 2.0 support
  - Multi-VRF support ("Segmentation over Single Overlay"), including Internet access
  - Mixed RR-based/RR-less deployment support

- BGP on Loopback (up to 7.2)
- Multi-VRF BGP on Loopback (up to 7.2)
- BGP per Overlay (up to 7.2)

## Overlay topology options

- [Single-regional and multi-regional](04-Overlay-Customization#multi-regional-support)
- [ADVPN within and between regions](04-Overlay-Customization#advpn)
- Hub-to-Hub tunnels [within](04-Overlay-Customization#hub-to-hub-tunnels-within-the-region) and [between](04-Overlay-Customization#multi-regional-support) regions
- [Spoke-to-Hub connectivity options: One-to-One, Many-to-One and Full-Mesh](06-Advanced-Hub-connection-options#overview)
- [IPSEC authentication: certificate-based and PSK](04-Overlay-Customization#ipsec-authentication) 
- [Redundant IPSEC tunnels ("monitor" feature)](04-Overlay-Customization#redundant-ipsec-tunnels-monitor-feature)
- [Overlay stickiness (legacy)](04-Overlay-Customization#overlay-stickiness)

## Other features

- [Automatic System Zone creation for FW policies](05-Other-Features#automatic-system-zone-creation)
- QoS: ingress/egress shaping profile 
- CRL support on Hubs