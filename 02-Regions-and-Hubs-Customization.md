# Regions

> Jinja Orchestrator versions: 7.4

| Variable      | Scope           | Description                     | Values               | Default | stateful |
|---------------|-----------------|---------------------------------|----------------------|---------|----------|
| `as`          | project.regions | AS number of the region         | e.g. '65001'         | -       | yes      |
| `lan_summary` | project.regions | Regional LAN summary            | e.g. '10.0.0.0/16'   | -       | yes      |
| `lo_summary`  | project.regions | Regional loopback summary       | e.g. '10.200.1.0/24' | -       | yes      |
| `pe_vrf`      | project.regions | PE VRF for multi-VRF deployment | \<int\>              | 1       | yes      |

| Variable      | Scope                | Description                       | Values               | Default | stateful |
|---------------|----------------------|-----------------------------------|----------------------|---------|----------|
| `id`          | project.regions.vrfs | VRF ID                            | e.g. '11'            | -       | yes      |
| `lan_summary` | project.regions.vrfs | Regional LAN summary per VRF      | e.g. '10.0.0.0/16'   | -       | yes      |
| `lo_summary`  | project.regions.vrfs | Regional loopback summary per VRF | e.g. '10.200.1.0/24' | -       | yes      |

The `regions` structure describes all the regions in the project:

```j2
{% set regions = {
    'Region1': {
      {# Region1 parameters #}
    },
    'Region2': {
      {# Region2 parameters #}
    }
    {# ... #}
  }
%}
```

At the very minimum, a region must include an AS number and a list of Hubs serving it (usually one or two):

```j2
{% set regions = {
    'SuperWAN': {
      'as': '65001',
      'hubs': [ 'site1-H1', 'site1-H2' ]
    }
  }
%}
```

In a multi-VRF deployment, one or more VRFs must be specified in the `vrfs` list, for example:

```j2
{% set regions = {
    'SuperWAN': {
      'as': '65001',
      'vrfs': [
        {
          'id': 11
        },
        {
          'id': 12
        }
      ],
      'hubs': [ 'site1-H1', 'site1-H2' ]
    }
  }
%}
```

In a multi-regional deployment, the regional loopback summary (`lo_summary`) must also be specified. If the deployment is 
both multi-regional and multi-VRF, the regional loopback summary must be specified per VRF.
