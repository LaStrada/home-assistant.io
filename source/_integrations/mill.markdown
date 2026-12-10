---
description: Instructions on how to integrate Mill heater into Home Assistant.
ha_release: 0.81
ha_domain: mill
---

Integrates Mill heater into Home Assistant.

{% include integrations/config_flow.md %}

You can configure it for cloud access or local access.
Local access requires Generation 3 heaters (Sold from Autumn 2021).
A number entity can configure the maximum power of the heaters.


## Supported functionality

### Switches

Local devices that support lock settings provide **Child lock** and **Commercial lock** switches.
The switches reflect the device's lock mode, so only one can be on at a time.
Both are configuration entities and are disabled by default.
To use them, [enable the entities](/common-tasks/general/#enabling-or-disabling-entities) on the device page.

{% include integrations/actions.md %}
