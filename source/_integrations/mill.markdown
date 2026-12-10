---
description: Instructions on how to integrate Mill heater into Home Assistant.
ha_release: 0.81
ha_domain: mill
---

Integrates Mill heater into Home Assistant.

{% include integrations/config_flow.md %}

You can configure it for cloud access or local access.
Local access is available on supported Generation 3 and Generation 4 devices.
For cloud-connected heaters, a number entity can configure the maximum power in watts.


## Supported functionality

### Numbers

Supported local heaters, including Generation 3 and Generation 4 panels, provide a **Heating power limit** number entity.
You can set the limit from 10% to 100% in steps of 1%.
The entity displays the limit reported by the heater.
Devices that do not support this setting, such as Mill smart plugs, do not provide this entity.

The entity is disabled by default.
To use it, [enable the entity](/common-tasks/general/#enabling-or-disabling-entities) on the device page.
Enabling it does not change the heater's existing limit.

{% include integrations/actions.md %}
