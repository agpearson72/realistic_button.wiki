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


## Base Template — realistic_button

Use this for lights, switches, sensors, media, etc. It automatically:

* Shows a bottom-anchored glow that matches the light’s color (rgb_color, hs_color, or temperature → hue).

* Can color-match light groups (via entity_id members).

* Supports Twinkly effects (multi-color radial blend) with a palette map.

* Optional state dot, badge, gloss, and full-card glow.


## Useful variables (base)


<html xmlns:v="urn:schemas-microsoft-com:vml"
xmlns:o="urn:schemas-microsoft-com:office:office"
xmlns:x="urn:schemas-microsoft-com:office:excel"
xmlns="http://www.w3.org/TR/REC-html40">

<head>

<meta name=ProgId content=Excel.Sheet>
<meta name=Generator content="Microsoft Excel 15">
<link id=Main-File rel=Main-File
href="file:///C:/Users/AGPEAR~1/AppData/Local/Temp/msohtmlclip1/01/clip.htm">
<link rel=File-List
href="file:///C:/Users/AGPEAR~1/AppData/Local/Temp/msohtmlclip1/01/clip_filelist.xml">
<style>
<!--table
	{mso-displayed-decimal-separator:"\.";
	mso-displayed-thousand-separator:"\,";}
@page
	{margin:.75in .7in .75in .7in;
	mso-header-margin:.3in;
	mso-footer-margin:.3in;}
.font0
	{color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;}
.font5
	{color:black;
	font-size:10.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Arial Unicode MS";
	mso-generic-font-family:auto;
	mso-font-charset:0;}
tr
	{mso-height-source:auto;}
col
	{mso-width-source:auto;}
br
	{mso-data-placement:same-cell;}
td
	{padding-top:1px;
	padding-right:1px;
	padding-left:1px;
	mso-ignore:padding;
	color:black;
	font-size:11.0pt;
	font-weight:400;
	font-style:normal;
	text-decoration:none;
	font-family:"Aptos Narrow", sans-serif;
	mso-font-charset:0;
	mso-number-format:General;
	text-align:general;
	vertical-align:bottom;
	border:none;
	mso-background-source:auto;
	mso-pattern:auto;
	mso-protection:locked visible;
	white-space:nowrap;
	mso-rotate:0;}
.xl63
	{font-weight:700;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl64
	{text-align:left;}
.xl65
	{font-size:10.0pt;
	font-family:"Arial Unicode MS";
	mso-generic-font-family:auto;
	mso-font-charset:0;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl66
	{text-align:left;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
.xl67
	{font-style:italic;
	text-align:left;
	vertical-align:middle;
	border:.5pt solid windowtext;
	white-space:normal;}
-->
</style>
</head>

<body link="#467886" vlink="#96607D">


Variable | Type | Default | Notes
-- | -- | -- | --
accent | color | var(--accent-color) | Fallback   accent
show_state_dot | bool | FALSE | Red/green   dot bottom-right
show_gloss | bool | FALSE | Enable   top gloss layer
gloss_top_opacity | 0–1 | 0.18 | Gloss   strength at top
gloss_mid_opacity | 0–1 | 0.06 | Mid-stop   opacity
gloss_mid_stop | % | 25 | Transition   stop (%)
gloss_break_stop | % | 46 | Fade-out   stop (%)
glow_full | bool | FALSE | Full-card   glow overlay
glow_full_alpha | 0–1 | 0.35 | Full-glow   strength
glow_blend_mode | string | screen | normal/screen
glow_origin_x/y | % | 50 / 88 | Radial   center
glow_radius_x/y | % | 120 / 90 | Radial   size
glow_falloff | % | 65 | Fade   distance
glow_for_non_lights | bool | TRUE | Glow   for switches/media
glow_non_light_color | color | accent | Non-light   glow color
glow_non_light_opacity | 0–1 | 0.35 | Non-light   glow opacity
icon_color_matches_light | bool | TRUE | Icon   adopts light color
twinkly_members | list | [] | Entities   to inspect for effect/color
twinkly_multi_mode | enum | blend | blend or single
twinkly_effect_map | dict | (provided) | Map   effect→single color
twinkly_effect_palettes | dict | (provided) | Effect→palette   (multi)



</body>

</html>
