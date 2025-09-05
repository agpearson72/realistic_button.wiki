## Realistic Buttons for Home Assistant

A set of polished button-card templates for lights, media, climate, fireplaces, and fans—designed to look realistic with soft depth, a glossy top, and dynamic “glow” that reflects device state (including true light colors and Twinkly effects).

> Templates included

> * realistic_button (base)

> * realistic_button_climate

> * realistic_button_fireplace

> * realistic_button_fan


## Installation

1. Ensure you’ve installed button-card (HACS or manual) and added its resource to Lovelace.

1. Copy the template YAML into your dashboard’s button_card_templates: section.

1. Use the examples below for each template.

> Tip: Keep the default aspect_ratio: 1/1 unless you explicitly want a rectangle. Avoid wrapping aspect_ratio in [[[ ... ]]]—it can break layout/stacking.


## Common Design & Anatomy

### Grid layout (default):
* i: icon, badge: tiny status pill

* n: name, s: state, l: label

### Special layers (absolute, full-card):

* custom_fields.gloss – subtle glass highlight

* custom_fields.glow – dynamic glow (radial or full)

* custom_fields.under_glow – faint color wash beneath content

* custom_fields.indicator – small red/green dot (optional)