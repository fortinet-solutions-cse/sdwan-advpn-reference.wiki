# Changelog

## Release 8.0

**19.09.2026**

   - Fix: set VRF only on Layer3 interfaces

**27.08.2026**

   - Add 'hw_switch_vlan' flag for platforms without virtual-switch-vlan support, such as 30G ([more info](05-Other-Features#hw_switch_vlan))


## Release 7.6

**19.09.2026**

   - Fix: set VRF only on Layer3 interfaces
   - Fix: support 512 VRFs

**27.08.2026**

   - Add 'hw_switch_vlan' flag for platforms without virtual-switch-vlan support, such as 30G ([more info](05-Other-Features#hw_switch_vlan))

**19.06.2026**

   - Fix: Update PQC config syntax (FOS 7.6.7+)

**08.06.2026**

   - Fix: specify DH groups for IKE phase2, support FSS

**12.05.2026**

   - Fix: explicitly set IKE keylife on Hubs

**21.04.2026**

   - Support PQC for IPSEC key exchange ([#60](https://github.com/fortinet-solutions-cse/sdwan-advpn-reference/pull/60))

**04.11.2025**

   - Support backbone interfaces for Hub-to-Hub tunnels, new 'backbone' role ([#55](https://github.com/fortinet-solutions-cse/sdwan-advpn-reference/pull/55))

**30.09.2025**

   - Use the new "remote-probe-timeout" in remote health-check on the Hubs (only for offline rendering, 7.6.4+)

**26.06.2025**

   - Fix: properly support a list of IPSEC tunnels to monitor (for Redundant IPSEC tunnels)

**16.06.2025**

   - Public release

   - **[IMPORTANT]** Starting from this release, for the FortiManager-based deployment, the Project Template must be called **"00-Project"** 
     (rather than simply "Project", as in the previous releases). This improves usability, because the Project Template will 
     now always be at the top of the CLI Template list in the FortiManager GUI. 
     - No change is necessary when using offline rendering.

## Release 7.4

**04.11.2025**

   - Support backbone interfaces for Hub-to-Hub tunnels, new 'backbone' role ([#54](https://github.com/fortinet-solutions-cse/sdwan-advpn-reference/pull/54))

**26.06.2025**

   - Fix: properly support a list of IPSEC tunnels to monitor (for Redundant IPSEC tunnels)

**10.04.2025**

   - Support non-root VDOM ([#44](/fortinet-solutions-cse/sdwan-advpn-reference/pull/44))
   - Support Redundant Interfaces ([#45](/fortinet-solutions-cse/sdwan-advpn-reference/pull/45))

**03.04.2025**

   - Support LAG (802.3ad Aggregate Interfaces) ([#42](/fortinet-solutions-cse/sdwan-advpn-reference/pull/42))
   - Fix: allow changing default IP on the "fortilink" interfaces

**31.01.2025**

   - Support certificate filtering during IPSEC authentication ([#40](/fortinet-solutions-cse/sdwan-advpn-reference/pull/40))

**22.01.2025**

   - Add meaningful IKE ID ([#39](/fortinet-solutions-cse/sdwan-advpn-reference/pull/39))

**29.11.2024**

   - Support Hubs with different set of overlays ([#37](/fortinet-solutions-cse/sdwan-advpn-reference/pull/37))

**28.11.2024**

   - Add optional Hub label for tunnel naming ([#32](/fortinet-solutions-cse/sdwan-advpn-reference/pull/32))
   - Support multi-regional deployment without LAN summaries ([#33](/fortinet-solutions-cse/sdwan-advpn-reference/pull/33))

**22.11.2024**

   - Fix: do not try to advertise LAN network when LAN IP is 'dhcp'

**13.11.2024**

   - Enhance Dynamic BGP support with remote-as-filter (7.4.5+) and allow Spoke-to-Hub shortcuts ([#29](/fortinet-solutions-cse/sdwan-advpn-reference/pull/29))

