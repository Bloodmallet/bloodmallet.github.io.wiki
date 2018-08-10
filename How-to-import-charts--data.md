## Experimental! Experimental! Experimental! Experimental!

## Including a chart from bloodmallet.com in a page

If you're able to use Highcharts in your page, then it's really easy to include a chart in your page. This feature is development right now, so things might change quite strongly. If you have feature requests, let me know.

Minimal example:
```html
<div id="bloodmallet_trinkets_patchwerk" data-wow-class="shaman" data-wow-spec="elemental">Loading...</div>

<script src="https://code.highcharts.com/highcharts.js"></script>
<script src="https://bloodmallet.com/js/bloodmallet_chart_import.min.js"></script>
```

A link back to bloodmallet.com is highly appreciated. And check out the options presented to support this project.

- [Patreon](https://www.patreon.com/bloodmallet) 
- [PayPal](https://www.paypal.me/bloodmallet)

## External requirements

- Highcharts license on your end
- include Highcharts script before this script

## Maximum implementation example
The script looks for divs with specific ids.
```html
 <div id="bloodmallet_azerite_traits_stacking_patchwerk" data-wow-class="shaman" data-wow-spec="elemental" data-background-color="#343a40" data-font-color="#f8f9fa" data-tooltip-engine="wowdb" >Loading...</div>
```

### Scheme

#### required in each div
- id="bloodmallet_[type]_[fight_style]"
- data-wow-class="[wow_class]"
- data-wow-spec="[wow_spec]"

#### optional
- data-tooltip-engine="[tooltip_engine]"
- data-background-color="[color]"
- data-font-color="[color]"

### [Placeholder] explanations

#### [type] options
What type of data should the chart show?
- trinkets
- azerite_items_chest
- azerite_items_head
- azerite_items_shoulders
- azerite_traits_itemlevel
- azerite_traits_stacking

#### [fight_style] options
What Fightstyle should be used for the chart?
- patchwerk
- hecticaddcleave

#### [wow_class] examples
About which World of Warcraft class the chart be?
- death_knight
- demon_hunter
- ...

#### [wow_spec] examples
About which World of Warcraft spec of the given class should the chart be?
- blood
- frost
- unholy
- havoc
- vengeance
- ...

#### [tooltip_engine] options
What kind of links should be generated to allow tooltips?
- wowhead - default
- wowdb
- none

#### [color] examples
You want to apply your own colors? Go ahead:
- red
- #343a40

## Getting data from bloodmallet.com
All data is public. You can always get it from `bloodmallet.com/json/[data_type]/[files].json`. You can do whatever you want with that data.