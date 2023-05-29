# Overview

If you have tried deploying your SD-WAN/ADVPN solution using the Jinja Templates presented in this repository, then you probably already know that they implement a simple 1:1 overlay-to-underlay mapping, when connecting the Spokes (Edges) to the Hubs. What does it mean? 

Suppose you have two WAN links on every site, INET and MPLS. You will define the two respective overlays on your Hub(s) and you will refer to them using `ol_type` in your profile. So your profile will look something like this:

```j2
# Device Profiles #}
{% set profiles = {

    'Hybrid': {
      'interfaces': [
        {
          'name': 'port1',
          'role': 'wan',
          'ol_type': 'INET',
          'ip': 'dhcp',
          'dia': true
        },
        {
          'name': 'port4',
          'role': 'wan',
          'ol_type': 'MPLS',
          'ip': 'dhcp'
        },
        {
          'name': 'port5',
          'role': 'lan',
          'ip': lan_ip
        }
      ]
    }     

  }
%}
```

The Jinja Templates will connect every WAN link on the Spoke to the overlay defined by the `ol_type` parameter. So in the above case, two overlay tunnels will be generated, one from "port1" and another from "port4":

<img src="https://github.com/fortinet-solutions-cse/sdwan-advpn-reference/assets/48552949/d586c8e0-8d71-4723-8d7d-ec640b4e1c12" width="250"  />

This may be good for most cases (and in INET/MPLS topologies it will even be the only feasible option), but sometimes a more complex Spoke-to-Hub connectivity would be preferred. 

Assuming that both WAN links on the Spoke are Internet connections (so there is no MPLS), we may want to build the following overlay topology, which we call **Many-to-One**:

<img src="https://github.com/fortinet-solutions-cse/sdwan-advpn-reference/assets/48552949/27181c6a-7612-4bab-83ed-511a0cd1c3a3" width="250"  />

Another variation is **Full-Mesh** (don't get confused: we are not talking about a full-mesh network topology, where all sites are connected to each other; we are only talking about a full-mesh connectivity between a Spoke and a Hub!):

<img src="https://github.com/fortinet-solutions-cse/sdwan-advpn-reference/assets/48552949/f9b9f38b-1764-4ae9-9544-10c309063b0e" width="250"  />

To summarize:

- In Many-to-One, a Spoke builds multiple tunnels (one from each of its WAN links) towards the same overlay endpoint on the Hub. 

- In Full-Mesh, a Spoke builds tunnels from each of its WAN links towards each of the overlay endpoints on the Hub.

At the moment, our Jinja Templates do not allow you to build these topologies. Let's see how you can add this support!


# What's the Difficulty?

The main caveat is with the tunnel naming. Our usual naming convention for the overlay tunnels is: 

```
H<hub_index>_<ol_type>
```

It's easy to see that we have a problem here... For example, if a Spoke wants to build two tunnels towards the INET overlay, one from "port1" and another from "port2" (Many-to-One), both these tunnels will be called "H1_INET". So they'll collapse with each other!

Similarly, if a Hub has two overlays, ISP1 and ISP2, and a Spoke wants to build a Full-Mesh from "port1" and "port2", this will result in four tunnels, but two of them will be called "H1_ISP1" and the other two - "H1_ISP2". Again, they'll collapse with each other!

Seems like the solution is trivial: we just need to add an index indicating the Spoke's WAN link! To get something like [ "H1_INET_1", "H1_INET_2" ] for the first case and [ "H1_ISP1_1", "H1_ISP1_2", "H1_ISP2_1", "H1_ISP2_2" ] for the second case. 

Indeed, this is what we are going to do, but we are hesitant to push it into the branch for everybody. 
Why not?

1. The easiest is just to change the naming convention for all, adding this WAN link index. So it will always be:

   ``` 
   H<hub_index>_<ol_type>_<wan_index> 
   ```

   But this wastes two extra characters in the tunnel name, and we know that its length is limited. Plus it will look ugly for those who don't really need those indexes - for example, for those who use the classical INET/MPLS topology or for those who are fine with the 1:1 mapping. 

2. It would be really cool if the Jinja Templates would add the WAN link index _only when needed_. That is, only if otherwise there would be a naming conflict. This is exactly what we will implement below! But it looks quite complex, so we are hesitant to push this logic for all - we'd like to emphasize that your Jinja Templates do not HAVE to be so complicated. 

So in the end, you will decide based on your project. Do you need this complex logic of detecting the need for WAN index? Or is it OK to just put it always there and keep things simple? Or maybe you don't need the index at all, and 1:1 mapping works just fine? 

As usual, you are free to choose...


# Let's Do It!

After so many words, let's finally show how this complex logic looks like... We are going to demonstrate it only for the "BGP on Loopback" design flavor, because that's the only design that allows these topologies ("BGP per Overlay" only supports 1:1 mapping, so you'd need to define separate overlays on the Hubs, and that can be done with the standard version of the Jinja Templates already).

For each WAN interface in the profile, you will now have a choice:
- either you set the `ol_type` value as before (and then there will be only one tunnel from this WAN link towards the specified overlay on each Hub - just as before)
- or you set the new `ol_type_list` value, which can include multiple overlays to connect to from this WAN link

So here is how you would define the "Many-to-One" profile:

```j2
# Device Profiles #}
{% set profiles = {

    'ManyToOne': {
      'interfaces': [
        {
          'name': 'port1',
          'role': 'wan',
          'ol_type': 'INET',
          'ip': 'dhcp',
          'dia': true
        },
        {
          'name': 'port2',
          'role': 'wan',
          'ol_type': 'INET',
          'ip': 'dhcp',
          'dia': true
        },
        {
          'name': 'port5',
          'role': 'lan',
          'ip': lan_ip
        }
      ]
    }     

  }
%}
```

And here is how you would define a Full-Mesh profile:

```j2
# Device Profiles #}
{% set profiles = {

    'FullMesh': {
      'interfaces': [
        {
          'name': 'port1',
          'role': 'wan',
          'ol_type_list': [ 'ISP1', 'ISP2' ],
          'ip': 'dhcp',
          'dia': true
        },
        {
          'name': 'port2',
          'role': 'wan',
          'ol_type_list': [ 'ISP1', 'ISP2' ],
          'ip': 'dhcp',
          'dia': true
        },
        {
          'name': 'port5',
          'role': 'lan',
          'ip': lan_ip
        }
      ]
    }     

  }
%}
```

Here is the addition to the template `02-Edge-Overlay.j2` that makes the magic work:

```j2
{% import 'Project' as project with context %}

{% for h in project.regions[region].hubs %}
{% set hubloop = loop %}
{% for i in project.profiles[profile].interfaces if i.role == 'wan' and i.name is defined %}
  {% set wanintfloop = loop %}
  {% set target_ol_types = [i.ol_type] if i.ol_type is defined else i.ol_type_list %}
  {% for ol_type in target_ol_types %}
    {% set all_ol_types = project.profiles[profile].interfaces|map(attribute="ol_type", default=' ')|list %}
    {% set all_ol_types = project.profiles[profile].interfaces|selectattr("ol_type_list", "defined")|sum(attribute="ol_type_list", start=all_ol_types) %}
    {% if all_ol_types|select("equalto", ol_type)|list|count > 1 %}
    {% set suffix = "_" + wanintfloop.index|string %}
    {% endif %}  
  config vpn ipsec phase1-interface
    edit "H{{ hubloop.index }}_{{ ol_type }}{{ suffix|default('') }}"
       // ... unchanged phase1-interface config    
    next
  end
  config vpn ipsec phase2-interface
    edit "H{{ hubloop.index }}_{{ ol_type }}{{ suffix|default('') }}"
      set phase1name "H{{ hubloop.index }}_{{ ol_type }}{{ suffix|default('') }}"
      // ... unchanged phase2-interface config
    next
  end
  {% endfor %}
{% endfor %}
{% endfor %}
```

Yes, exactly... all that ugly part above is the reason why we don't want to push it for all! We are making our Jinja Templates too smart - in fact, smarter than templates should be. Obviously, an external scripting language (e.g. Python) is a better choice for this kind of logic. But just out of curiousity (and just for fun), let us explain how this works...

```j2
{% for h in project.regions[region].hubs %}
{% set hubloop = loop %}
{% for i in project.profiles[profile].interfaces if i.role == 'wan' and i.name is defined %}
```

For each Hub serving the region and for each WAN interface in the profile

```j2
  {% set target_ol_types = [i.ol_type] if i.ol_type is defined else i.ol_type_list %}
  {% for ol_type in target_ol_types %}
```

Get the list of overlays to connect to (either `ol_type` converted into a list or just `ol_type_list` - whichever is set).
Then, for each overlay to which we should connect:

```j2
    {% set all_ol_types = project.profiles[profile].interfaces|map(attribute="ol_type", default=' ')|list %}
    {% set all_ol_types = project.profiles[profile].interfaces|selectattr("ol_type_list", "defined")|sum(attribute="ol_type_list", start=all_ol_types) %}
    {% if all_ol_types|select("equalto", ol_type)|list|count > 1 %}
    {% set suffix = "_" + wanintfloop.index|string %}
    {% endif %}  
```

Look through all other values defined in `ol_type` and `ol_type_list` (on all WAN interfaces in the profile), to see if there is any duplicate. If yes, then we MUST use the suffix. Otherwise the `suffix` variable will remain unset.

```j2
edit "H{{ hubloop.index }}_{{ ol_type }}{{ suffix|default('') }}"
```

This is the new naming convention for the tunnels. Note that we add the `suffix` in the end. Which is either set to `_<wan_index>` or just unset (hence empty).


# Testing

Test profiles:

```j2
{# Device Profiles #}
{% set profiles = {

    'DualISP': {
      'interfaces': [
        {
          'name': 'port1',
          'role': 'wan',
          'ol_type': 'ISP1',
          'ip': 'dhcp',
          'dia': true
        },
        {
          'name': 'port2',
          'role': 'wan',
          'ol_type': 'ISP2',
          'ip': 'dhcp',
          'dia': true
        },
        {
          'name': 'port5',
          'role': 'lan',
          'ip': lan_ip
        }
      ]
    },

    'ManyToOne': {
      'interfaces': [
        {
          'name': 'port1',
          'role': 'wan',
          'ol_type': 'ISP1',
          'ip': 'dhcp',
          'dia': true
        },
        {
          'name': 'port2',
          'role': 'wan',
          'ol_type': 'ISP1',
          'ip': 'dhcp',
          'dia': true
        },
        {
          'name': 'port5',
          'role': 'lan',
          'ip': lan_ip
        }
      ]
    },
    
    'FullMesh': {
      'interfaces': [
        {
          'name': 'port1',
          'role': 'wan',
          'ol_type_list': [ 'ISP1', 'ISP2' ],
          'ip': 'dhcp',
          'dia': true
        },
        {
          'name': 'port2',
          'role': 'wan',
          'ol_type_list': ['ISP1', 'ISP2' ],
          'ip': 'dhcp',
          'dia': true
        },
        {
          'name': 'port5',
          'role': 'lan',
          'ip': lan_ip
        }
      ]
    }        

  }
%}
```

Test inventory:

```json
{
  "Hub": {

  },

  "Edge": {

    "site1-1": {
      "hostname": "site1-1",
      "loopback": "10.200.1.1",
      "profile": "DualISP",
      "region": "West",
      "lan_ip": "10.0.1.1/24"
    },

    "site1-2": {
      "hostname": "site1-2",
      "loopback": "10.200.1.2",
      "profile": "ManyToOne",
      "region": "West",
      "lan_ip": "10.0.2.1/24"
    },
    
    "site1-3": {
      "hostname": "site1-3",
      "loopback": "10.200.1.3",
      "profile": "FullMesh",
      "region": "West",
      "lan_ip": "10.0.3.1/24"
    }    

  }
}
```

Rendering:

```
./render_config.py -f bgp-on-loopback -i inventory.json -p Project.j2 --skip-optional
```

Results:

- For "site1-1" we generate H1_ISP1, H1_ISP2. As expected, no potential conflicts, hence no WAN indexes. 

- For "site1-2" we generate H1_ISP1_1, H1_ISP1_2. As expected, we need indexes, because we build two tunnels towards ISP1.

- For "site1-3" we generate H1_ISP1_1, H1_ISP1_2, H1_ISP2_1, H1_ISP2_2. Again, as expected.

Overcomplicated? Yes!
Should you do this? Probably not this way!

But it works...