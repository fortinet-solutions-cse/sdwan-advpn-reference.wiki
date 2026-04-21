In this Wiki we document currently supported options and features.  
It is a good idea to start reading from the [first](01-Basic-Operation) page. 
Alternatively, use the navigation pane at the right or click on the individual features in the list below to get more details.

You can track the latest additions and fixes [here](99-Changelog).
 
# Supported Features

## Scope of configuration

- Native support of heterogenous deployments (sites with different connectivity)
- Underlay interfaces and general device settings
- Overlay tunnels (within and between regions)
- Overlay routing (within and between regions)
- [Optional] SD-WAN configuration (recommended only when using without FortiManager)
- [Optional] Firewall Policies (recommended only when using without FortiManager)

## Underlay options

- [DHCP and static IP](03-Underlay-Customization#ip-address)
- [VLAN tagging](03-Underlay-Customization#vlans)
- [PPPoE support](03-Underlay-Customization#pppoe) (7.4+)
- [Bridging](03-Underlay-Customization#bridging) (built-in hardware switches, incl. virtual-switch-vlan support)
- [LAG support](03-Underlay-Customization#lag-8023ad-and-redundant-interface)
- [FEX support](03-Underlay-Customization#managed-fortiextender-fex)
- [FortiLink (SD-Branch) support](03-Underlay-Customization#managed-fortiswitch-fortilink)
- [DHCP Server](03-Underlay-Customization#dhcp-server) for LAN clients
- [DHCP Relay](03-Underlay-Customization#dhcp-relay) for LAN clients
- [Underlay Loopback](03-Underlay-Customization#underlay-loopbacks) (dedicated source IP for all local-out traffic, e.g. routable public IP or provider-independent IP)
- [QoS: ingress/egress shaping profile](03-Underlay-Customization#qos)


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
- [ADVPN within and between regions](04-Overlay-Customization#advpn), including Spoke-to-Spoke and Spoke-to-Hub shortcuts
- Hub-to-Hub tunnels [within](04-Overlay-Customization#hub-to-hub-tunnels-within-the-region) and [between](04-Overlay-Customization#multi-regional-support) regions
- [Backbone for Hub-to-Hub connectivity](04-Overlay-Customization#backbone-for-hub-to-hub-connectivity)
- [Spoke-to-Hub connectivity options: One-to-One, Many-to-One and Full-Mesh](06-Advanced-Hub-Connectivity-Options#overview)
- [IPSEC authentication: certificate-based and PSK](04-Overlay-Customization#ipsec-authentication)
- [Post-Quantum Cryptography for IPSEC key exchange](04-Overlay-Customization#post-quantum-cryptography)
- [Redundant IPSEC tunnels](04-Overlay-Customization#redundant-ipsec-tunnels-monitor-feature) ("monitor" feature)
- [Overlay stickiness](04-Overlay-Customization#overlay-stickiness) (legacy)

## Other features

- [Automatic System Zone creation for FW policies](05-Other-Features#automatic-system-zone-creation)
- [Non-Root VDOM support](05-Other-Features#non-root-vdom-support) (7.4+)
- [CRL support](05-Other-Features#crl-support) on Hubs (7.4+)