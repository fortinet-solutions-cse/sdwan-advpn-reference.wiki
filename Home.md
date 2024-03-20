In this Wiki we document currently supported options and features. 
Use the navigation pane at the right or click on the individual features to get more details.
 
# Supported Features

## Scope of configuration:

- Native support of heterogenous deployments (sites with different connectivity)
- Underlay interfaces and general device settings
- Overlay tunnels (within and between regions)
- Overlay routing (within and between regions)
- [Optional] SD-WAN configuration (recommended only when using without FortiManager)
- [Optional] Firewall Policies (recommended only when using without FortiManager)

## Underlay options:

- DHCP and static IP
- VLAN tagging
- PPPoE support
- Bridging (built-in hardware switches, incl. virtual-switch-vlan support)
- FEX support
- FortiLink (SD-Branch) support
- DHCP Server for LAN clients
- DHCP Relay for LAN clients
- Underlay Loopback (dedicated source IP for all local-out traffic, e.g. routable public IP or provider-independent IP)

## List of supported overlay network designs:

- Dynamic BGP on Loopback (unified), 7.4+
  - RR-based and RR-less ADVPN support
  - ADVPN 2.0 support
  - Multi-VRF support ("Segmentation over Single Overlay"), including Internet access
  - Mixed RR-based/RR-less deployment support

- BGP on Loopback (up to 7.2)
- Multi-VRF BGP on Loopback (up to 7.2)
- BGP per Overlay (up to 7.2)

## Overlay topology options:

- [Single-regional and multi-regional](03-Overlay-Customization#multi-regional-support)
- [ADVPN within and between regions](03-Overlay-Customization#advpn)
- Hub-to-Hub tunnels [within](03-Overlay-Customization#hub-to-hub-tunnels-within-the-region) and [between](03-Overlay-Customization#multi-regional-support) regions
- [Spoke-to-Hub connectivity options: One-to-One, Many-to-One and Full-Mesh](05-Advanced-Hub-connection-options:-Many-to-One-and-Full-Mesh)
- [IPSEC authentication: certificate-based and PSK](03-Overlay-Customization#ipsec-authentication) 
- [Redundant IPSEC tunnels ("monitor" feature)](03-Overlay-Customization#redundant-ipsec-tunnels-monitor-feature)
- [Overlay stickiness (legacy)](03-Overlay-Customization#overlay-stickiness)

## Other features:

- Automatic System Zone creation for FW policies
- QoS: ingress/egress shaping profile 
- CRL support on Hubs